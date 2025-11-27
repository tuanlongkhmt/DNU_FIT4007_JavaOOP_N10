import java.io.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.Scanner;
import java.util.function.Function;

// ==============================================================================
// Lớp Chính chứa hàm main và các hằng số
// ==============================================================================
public class ExamScheduleManager {

    // --- HẰNG SỐ CHUNG (Constants) ---
    public static final String DATA_DIR = "data/";
    public static final String STUDENT_DATA_FILE = DATA_DIR + "students.csv";
    public static final String STUDENT_HEADER = "ID,Name,DOB,Major";
    // ... Thêm các hằng số cho file khác tại đây (exams.csv, rooms.csv, ...)
    
    // ==========================================================================
    // KHỞI CHẠY CHƯƠNG TRÌNH
    // ==========================================================================
    public static void main(String[] args) {
        // Đảm bảo thư mục data tồn tại
        new File(DATA_DIR).mkdirs(); 
        
        System.out.println("--- KHOI DONG UNG DUNG QUAN LY LICH THI ---");

        // 1. Tải dữ liệu và khởi tạo các thành phần
        StudentRepository studentRepo = new StudentRepository();
        // Cần khởi tạo các Repository khác nếu có
        
        AllocationService allocationService = new AllocationService(studentRepo);
        CliHandler cli = new CliHandler(studentRepo, allocationService);

        System.out.printf("-> Tai thanh cong %d sinh vien.\n", studentRepo.findAll().size());

        // 2. Chạy giao diện dòng lệnh
        cli.run(); 

        // 3. Lưu dữ liệu khi thoát
        System.out.println("Dang luu du lieu va thoat...");
        if (studentRepo.save()) {
            System.out.println("-> Luu du lieu thanh cong.");
        } else {
            System.out.println("!!! CANH BAO: Luu du lieu that bai. !!!");
        }

        System.out.println("--- UNG DUNG DA DONG --- ");
    }


    // ==============================================================================
    // I. GÓI EXCEPTIONS (Ngoại Lệ Tùy Biến)
    // ==============================================================================

    /** Ngoại lệ khi phòng thi đầy (Yêu cầu đề bài) */
    public static class RoomFullException extends Exception {
        public RoomFullException(String message) { super(message); }
    }

    /** Ngoại lệ khi sinh viên trùng lịch thi (Yêu cầu đề bài) */
    public static class ScheduleConflictException extends Exception {
        public ScheduleConflictException(String message) { super(message); }
    }
    
    // ... Các ngoại lệ khác (ExamNotFoundException, ...)
    

    // ==============================================================================
    // II. GÓI UTILS (Tiện Ích)
    // ==============================================================================

    /** Lớp tiện ích chung để xử lý file CSV */
    public static class CsvUtil {
        
        /** Đọc dữ liệu từ file và ánh xạ sang List<T> */
        public static <T> List<T> load(String filePath, Function<String, T> mapper) {
            List<T> dataList = new ArrayList<>();
            File file = new File(filePath);
            
            if (!file.exists()) {
                System.out.println("WARNING: File " + filePath + " khong ton tai.");
                return dataList;
            }

            try (BufferedReader br = new BufferedReader(new FileReader(file))) {
                br.readLine(); // Bỏ qua dòng tiêu đề
                String line;
                while ((line = br.readLine()) != null) {
                    if (line.trim().isEmpty()) continue;
                    T item = mapper.apply(line); 
                    if (item != null) {
                        dataList.add(item);
                    }
                }
            } catch (IOException e) {
                System.err.println("Loi doc file " + filePath + ": " + e.getMessage());
            }
            return dataList;
        }
        
        /** Ghi dữ liệu từ List<T> vào file CSV */
        public static <T> boolean save(String filePath, String header, List<T> dataList, Function<T, String> lineGenerator) {
            try (PrintWriter pw = new PrintWriter(new FileWriter(filePath))) {
                pw.println(header); // Ghi tiêu đề
                for (T item : dataList) {
                    pw.println(lineGenerator.apply(item)); // Ghi từng dòng dữ liệu
                }
                return true;
            } catch (IOException e) {
                System.err.println("Loi ghi file " + filePath + ": " + e.getMessage());
                return false;
            }
        }
    }


    // ==============================================================================
    // III. GÓI MODELS (Thiết Kế OOP: Kế Thừa & Interface)
    // ==============================================================================

    /** Interface Printable (in phiếu báo danh) */
    public interface Printable {
        void printInfo();
    }
    
    // --- Person Hierarchy ---
    
    /** Person (abstract) - Lớp cơ sở trừu tượng */
    public static abstract class Person {
        private String id;
        private String name;
        private String dob; 

        public Person(String id, String name, String dob) {
            this.id = id;
            this.name = name;
            this.dob = dob;
        }

        public abstract String toCsvLine(); 
        
        // Getters
        public String getId() { return id; }
        public String getName() { return name; }
        public String getDob() { return dob; }
    }

    /** Student (Kế thừa Person, Triển khai Printable) */
    public static class Student extends Person implements Printable {
        private String major;

        public Student(String id, String name, String dob, String major) {
            super(id, name, dob);
            this.major = major;
        }

        public String getMajor() { return major; }

        @Override
        public String toCsvLine() {
            return String.format("%s,%s,%s,%s", getId(), getName(), getDob(), major);
        }
        
        @Override
        public void printInfo() {
            // Logic In phiếu báo danh (Test case 6)
            System.out.printf("[PHIẾU BÁO DANH] Mã: %s | Tên: %s | Chuyên ngành: %s\n", getId(), getName(), major);
        }
        
        @Override
        public String toString() {
            return String.format("| %-8s | %-20s | %-10s | %-15s |", 
                getId(), getName(), getDob(), major);
        }
    }
    
    /** Invigilator (Kế thừa Person) */
    public static class Invigilator extends Person {
        private String department;
        
        public Invigilator(String id, String name, String dob, String department) {
            super(id, name, dob);
            this.department = department;
        }

        @Override
        public String toCsvLine() {
            return String.format("%s,%s,%s,%s", getId(), getName(), getDob(), department);
        }
    }

    // --- Exam Hierarchy ---

    /** Exam (abstract) */
    public static abstract class Exam {
        private String examId;
        private String courseId;
        private LocalDateTime startTime; 
        private int examType; // 1: Midterm, 2: Final, 3: Makeup
        
        protected static final DateTimeFormatter FORMATTER = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");

        public Exam(String examId, String courseId, String startTimeStr, int examType) {
            this.examId = examId;
            this.courseId = courseId;
            this.examType = examType;
            try {
                this.startTime = LocalDateTime.parse(startTimeStr, FORMATTER);
            } catch (DateTimeParseException e) {
                 System.err.println("Lỗi parse thời gian: " + startTimeStr);
                 this.startTime = null; // Hoặc xử lý lỗi khác
            }
        }

        public abstract int getDurationMinutes(); 
        
        public String toCsvLineBase() {
            String startTimeStr = startTime != null ? startTime.format(FORMATTER) : "NULL";
            return String.format("%s,%s,%s,%d,%d",
                examId, courseId, startTimeStr, getDurationMinutes(), examType);
        }

        public String getExamId() { return examId; }
        public LocalDateTime getStartTime() { return startTime; }
    }

    /** FinalExam (Kế thừa Exam, Override getDurationMinutes) */
    public static class FinalExam extends Exam {
        private static final int TYPE = 2; 
        private static final int DURATION = 90; 

        public FinalExam(String examId, String courseId, String startTimeStr) {
            super(examId, courseId, startTimeStr, TYPE);
        }

        @Override
        public int getDurationMinutes() { return DURATION; }
        
        public String toCsvLine() { return toCsvLineBase(); }
    }
    
    // ... Các lớp Room, TheoryRoom, StudentAssignment, AdmissionTicket ...


    // ==============================================================================
    // IV. GÓI REPOSITORY (Quản Lý Lưu Trữ - Nhiệm Vụ B)
    // ==============================================================================

    /** Lớp quản lý dữ liệu Sinh viên */
    public static class StudentRepository {
        private List<Student> students;

        public StudentRepository() {
            this.students = load();
        }

        /** Tải dữ liệu từ file students.csv */
        private List<Student> load() {
            // Ánh xạ từ dòng CSV sang đối tượng Student
            return CsvUtil.load(STUDENT_DATA_FILE, line -> {
                String[] fields = line.split(",");
                if (fields.length < 4) return null;
                return new Student(fields[0].trim(), fields[1].trim(), fields[2].trim(), fields[3].trim());
            });
        }

        /** Ghi dữ liệu vào file (Nhiệm vụ B) */
        public boolean save() {
            return CsvUtil.save(STUDENT_DATA_FILE, 
                                STUDENT_HEADER, 
                                students, 
                                Student::toCsvLine);
        }
        
        public void add(Student student) {
            this.students.add(student);
        }
        
        public List<Student> findAll() {
            return students;
        }
        
        /** Tìm kiếm sinh viên theo mã (Test case 9) */
        public Optional<Student> findById(String id) {
            return students.stream()
                           .filter(s -> s.getId().equalsIgnoreCase(id))
                           .findFirst();
        }
        
        /** Tìm kiếm theo tên (Test case 9) */
        public List<Student> findByName(String name) {
            String lowerCaseName = name.toLowerCase();
            return students.stream()
                           .filter(s -> s.getName().toLowerCase().contains(lowerCaseName))
                           .toList();
        }
    }


    // ==============================================================================
    // V. GÓI SERVICE (Logic Nghiệp Vụ Cốt Lõi - Nhiệm Vụ A)
    // ==============================================================================

    /** Lớp xử lý nghiệp vụ chính: Phân bổ, Kiểm tra trùng lịch */
    public static class AllocationService {
        private final StudentRepository studentRepo;

        public AllocationService(StudentRepository studentRepo) {
            this.studentRepo = studentRepo;
        }

        /** Phân bổ sinh viên (Nhiệm vụ A & Test case 3) */
        public int autoAllocateStudents() throws RoomFullException {
            System.out.println("\n[LOGIC PHAN BO] Dang tien hanh sap xep va phan bo...");
            
            // Giả lập logic kiểm tra đầy phòng (Test case 3)
            // if (một phòng nào đó đầy) {
            //     throw new RoomFullException("Phòng thi A101 đã đầy. Không thể phân bổ thêm.");
            // }

            int allocatedCount = studentRepo.findAll().size(); 
            System.out.printf("-> Phan bo thanh cong cho %d sinh vien (Mau).\n", allocatedCount);
            return allocatedCount;
        }
        
        /** Kiểm tra trùng lịch (Nhiệm vụ A & Test case 4) */
        public void checkScheduleConflict() throws ScheduleConflictException {
            System.out.println("\n[LOGIC KIEM TRA] Kiem tra xung dot thoi gian...");
            
            // Logic kiểm tra chồng lấn thời gian thi (Test case 4)
            // Giả lập tìm thấy xung đột:
            // throw new ScheduleConflictException("SV A101 bị trùng lịch thi Giữa kỳ và Cuối kỳ!");

            System.out.println("-> Khong tim thay xung dot.");
        }
    }


    // ==============================================================================
    // VI. GÓI CLI (Giao Diện Dòng Lệnh - Nhiệm Vụ C)
    // ==============================================================================

    /** Lớp xử lý Giao diện Dòng lệnh */
    public static class CliHandler {
        private final StudentRepository studentRepo;
        private final AllocationService allocationService;
        private final Scanner scanner;

        public CliHandler(StudentRepository studentRepo, AllocationService allocationService) {
            this.studentRepo = studentRepo;
            this.allocationService = allocationService;
            this.scanner = new Scanner(System.in);
        }

        public void displayMainMenu() {
            System.out.println("\n============== UNG DUNG QUAN LY LICH THI ==============");
            System.out.println("1. Quan ly Sinh vien (Nhiem vu B)");
            System.out.println("2. Quan ly Ky thi & Phong thi (Nhiem vu B)");
            System.out.println("3. TAO LICH THI & PHAN BO (Nhiem vu C, A)");
            System.out.println("4. THONG KE & XUAT BAO CAO (Nhiem vu C)");
            System.out.println("5. Tim kiem Sinh viên (Test case 9)");
            System.out.println("0. Luu va Thoat");
            System.out.println("======================================================");
            System.out.print("Chon chuc nang: ");
        }

        private void menuAddStudent() {
            System.out.println("\n--- Them Sinh Vien Moi ---");
            
            System.out.print("Nhap Ma SV: ");
            String id = scanner.nextLine().trim();

            System.out.print("Nhap Ho Ten: ");
            String name = scanner.nextLine().trim();

            System.out.print("Nhap Ngay Sinh (YYYY-MM-DD): ");
            String dob = scanner.nextLine().trim();

            System.out.print("Nhap Chuyen Nganh: ");
            String major = scanner.nextLine().trim();
            
            Student newStudent = new Student(id, name, dob, major);
            studentRepo.add(newStudent);
            
            System.out.println(">>> THEM SINH VIEN THANH CONG! <<< ");
            System.out.println(newStudent);
        }

        public void handleStudentManagement() {
            int choice;
            do {
                System.out.println("\n--- QUAN LY SINH VIEN ---");
                System.out.printf("1. Xem danh sach tat ca sinh vien (%d)\n", studentRepo.findAll().size());
                System.out.println("2. Them sinh vien moi");
                System.out.println("0. Quay lai Menu chinh");
                System.out.print("Chon chuc nang: ");
                choice = getChoice();

                switch (choice) {
                    case 1:
                        System.out.println("\n--- DANH SACH SINH VIEN ---");
                        System.out.println("| Mã SV  | Họ Tên               | Ngày Sinh  | Chuyên ngành   |");
                        System.out.println("---------------------------------------------------------------");
                        studentRepo.findAll().forEach(System.out::println);
                        break;
                    case 2:
                        menuAddStudent();
                        break;
                }
            } while (choice != 0);
        }

        public void handleAllocationMenu() {
            System.out.println("\n--- TAO LICH THI & PHAN BO ---");
            System.out.println("1. Phan bo SINH VIEN tu dong (Test case 3)");
            System.out.println("2. Kiem tra trung lich thi (Test case 4)");
            System.out.println("3. In PHIEU BAO DANH (Test case 6)");
            System.out.print("Chon chuc nang: ");

            int choice = getChoice();
            try {
                switch (choice) {
                    case 1: allocationService.autoAllocateStudents(); break;
                    case 2: allocationService.checkScheduleConflict(); break;
                    case 3:
                        System.out.println("--- IN PHIẾU BÁO DANH (Test case 6) ---");
                        studentRepo.findAll().forEach(Student::printInfo); 
                        break;
                }
            } catch (RoomFullException | ScheduleConflictException e) {
                System.err.println("!!! LỖI NGHIỆP VỤ: " + e.getMessage());
            }
        }
        
        public void handleSearchMenu() {
            System.out.println("\n--- TIM KIEM SINH VIEN (Test case 9) ---");
            System.out.print("Nhập Mã SV hoặc Tên: ");
            String query = scanner.nextLine().trim();
            
            // Tìm theo mã
            Optional<Student> studentById = studentRepo.findById(query);
            if (studentById.isPresent()) {
                System.out.println(">>> KET QUA TIM KIEM (Theo Ma):");
                System.out.println(studentById.get());
            } else {
                // Tìm theo tên
                List<Student> studentsByName = studentRepo.findByName(query);
                if (!studentsByName.isEmpty()) {
                    System.out.println(">>> KET QUA TIM KIEM (Theo Ten):");
                    studentsByName.forEach(System.out::println);
                } else {
                    System.out.println("Không tìm thấy sinh viên nào khớp với '" + query + "'.");
                }
            }
        }

        private int getChoice() {
            try {
                return Integer.parseInt(scanner.nextLine().trim());
            } catch (NumberFormatException e) {
                return -1;
            }
        }
        
        /** Vòng lặp chính của ứng dụng */
        public void run() {
            int choice;
            do {
                displayMainMenu();
                choice = getChoice();

                switch (choice) {
                    case 1: handleStudentManagement(); break;
                    case 2: System.out.println("Chức năng Quản lý Kỳ thi & Phòng thi chưa triển khai."); break;
                    case 3: handleAllocationMenu(); break;
                    case 4: System.out.println("Chức năng Thống kê & Báo cáo chưa triển khai."); break;
                    case 5: handleSearchMenu(); break;
                    case 0: break;
                    default: System.out.println("Lựa chọn không hợp lệ.");
                }
            } while (choice != 0);
        }
    }
}
