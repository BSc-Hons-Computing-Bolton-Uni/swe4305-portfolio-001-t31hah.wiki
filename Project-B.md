# Code

package ProjectB;

import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

// Enum for Grade Classification with values in logical order
enum Grade {
    A("First Class"),
    B("Upper Second Class"),
    C("Lower Second Class"),
    D("Third Class"),
    F("Fail");

    private final String classification;

    Grade(String classification) {
        this.classification = classification;
    }

    public String getClassification() {
        return classification;
    }
}

// Class to Represent Marks and Calculate Grades
class Mark {
    private final int markValue;

    public Mark(int markValue) {
        if (markValue < 0 || markValue > 100) {
            throw new IllegalArgumentException("Mark must be between 0 and 100.");
        }
        this.markValue = markValue;
    }

    public int getMarkValue() {
        return markValue;
    }

    // Method to calculate grade based on predefined range
    public Grade calculateGrade() {
        if (markValue >= 70) {
            return Grade.A;
        } else if (markValue >= 60) {
            return Grade.B;
        } else if (markValue >= 50) {
            return Grade.C;
        } else if (markValue >= 40) {
            return Grade.D;
        } else {
            return Grade.F;
        }
    }
}

// Class to Represent a Student
class Student {
    private final int studentId;
    private final String name;
    private final List<Mark> marks;

    public Student(int studentId, String name) {
        this.studentId = studentId;
        this.name = name;
        this.marks = new ArrayList<>();
    }

    public int getStudentId() {
        return studentId;
    }

    public String getName() {
        return name;
    }

    public void addMark(Mark mark) {
        marks.add(mark);
    }

    public List<Mark> getMarks() {
        return marks;
    }

    public Grade getGradeForModule(int index) {
        if (index >= 0 && index < marks.size()) {
            return marks.get(index).calculateGrade();
        }
        return null;
    }
}

// Class to Represent a Module and Handle Stats
class Module {
    private final int moduleCode;
    private final String moduleName;
    private final List<Student> students;

    public Module(int moduleCode, String moduleName) {
        this.moduleCode = moduleCode;
        this.moduleName = moduleName;
        this.students = new ArrayList<>();
    }

    public int getModuleCode() {
        return moduleCode;
    }

    public String getModuleName() {
        return moduleName;
    }

    public void addStudent(Student student) {
        students.add(student);
    }

    public List<Student> getStudents() {
        return students;
    }

    // Method to calculate the mean, max, and min marks for the module
    public void calculateStats() {
        double total = 0;
        int count = 0;
        int max = Integer.MIN_VALUE;
        int min = Integer.MAX_VALUE;

        for (Student student : students) {
            for (Mark mark : student.getMarks()) {
                int markValue = mark.getMarkValue();
                total += markValue;
                if (markValue > max) max = markValue;
                if (markValue < min) min = markValue;
                count++;
            }
        }

        if (count > 0) {
            double mean = total / count;
            System.out.println("Module: " + moduleName);
            System.out.println("Mean Mark: " + mean);
            System.out.println("Max Mark: " + max);
            System.out.println("Min Mark: " + min);
        } else {
            System.out.println("No marks available to calculate stats.");
        }
    }
}

// Main Class to Run the Application and Interface with the User
class Solution {

    private static final Scanner scanner = new Scanner(System.in);
    private static final List<Module> modules = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            showMenu();
            int choice = getIntInput("Choose an option: ");
            switch (choice) {
                case 1:
                    addStudentToModule();
                    break;
                case 2:
                    updateMarks();
                    break;
                case 3:
                    displayGrades();
                    break;
                case 4:
                    calculateModuleStats();
                    break;
                case 5:
                    return; // Exit program
                default:
                    System.out.println("Invalid option. Try again.");
            }
        }
    }

    private static void showMenu() {
        System.out.println("\n=== Student Management System ===");
        System.out.println("1. Add student to module");
        System.out.println("2. Update student marks");
        System.out.println("3. Display student grades");
        System.out.println("4. Calculate module stats");
        System.out.println("5. Exit");
    }

    private static void addStudentToModule() {
        int moduleCode = getIntInput("Enter Module Code: ");
        Module module = findModuleByCode(moduleCode);

        // If module doesn't exist, create it
        if (module == null) {
            System.out.print("Enter Module Name: ");
            String moduleName = scanner.nextLine();
            module = new Module(moduleCode, moduleName);
            modules.add(module);
            System.out.println("New module created: " + moduleName);
        }

        int studentId = getIntInput("Enter Student ID: ");

        // Check if the student ID already exists in this module
        if (findStudentById(module, studentId) != null) {
            System.out.println("Student with this ID already exists in this module. Please enter a different student ID.");
            return;
        }

        System.out.print("Enter Student Name: ");
        String studentName = scanner.nextLine();

        Student student = new Student(studentId, studentName);
        module.addStudent(student);

        System.out.println("Student " + studentName + " (ID: " + studentId + ") added to module: " + module.getModuleName());
    }

    private static void updateMarks() {
        int moduleCode = getIntInput("Enter Module Code: ");
        Module module = findModuleByCode(moduleCode);

        if (module != null) {
            int studentId = getIntInput("Enter Student ID: ");
            Student student = findStudentById(module, studentId);

            if (student != null) {
                int markValue = getIntInput("Enter Mark (0-100): ");
                try {
                    Mark mark = new Mark(markValue);
                    student.addMark(mark);
                    System.out.println("Mark " + markValue + " added for student: " + student.getName() + " (ID: " + studentId + ")");
                } catch (IllegalArgumentException e) {
                    System.out.println("Error: " + e.getMessage());
                }
            } else {
                System.out.println("Student not found in this module.");
            }
        } else {
            System.out.println("Module not found.");
        }
    }

    private static void displayGrades() {
        int moduleCode = getIntInput("Enter Module Code: ");
        Module module = findModuleByCode(moduleCode);

        if (module != null) {
            int studentId = getIntInput("Enter Student ID: ");
            Student student = findStudentById(module, studentId);

            if (student != null) {
                System.out.println("Grades for student " + student.getName() + " (ID: " + studentId + "):");
                List<Mark> marks = student.getMarks();

                if (marks.isEmpty()) {
                    System.out.println("No marks recorded for this student.");
                } else {
                    for (int i = 0; i < marks.size(); i++) {
                        Mark mark = marks.get(i);
                        Grade grade = mark.calculateGrade();
                        System.out.println("Mark " + (i+1) + ": " + mark.getMarkValue() +
                                ", Grade: " + grade +
                                " (" + grade.getClassification() + ")");
                    }
                }
            } else {
                System.out.println("Student not found in this module.");
            }
        } else {
            System.out.println("Module not found.");
        }
    }

    private static void calculateModuleStats() {
        int moduleCode = getIntInput("Enter Module Code: ");
        Module module = findModuleByCode(moduleCode);

        if (module != null) {
            module.calculateStats();
        } else {
            System.out.println("Module not found.");
        }
    }

    // Method to safely get integer input
    private static int getIntInput(String prompt) {
        int input;
        while (true) {
            System.out.print(prompt);
            try {
                input = Integer.parseInt(scanner.nextLine());
                break; // Exit loop when a valid integer is entered
            } catch (NumberFormatException e) {
                System.out.println("Invalid input. Please enter a valid integer.");
            }
        }
        return input;
    }

    private static Module findModuleByCode(int moduleCode) {
        for (Module module : modules) {
            if (moduleCode == module.getModuleCode()) {
                return module;
            }
        }
        return null;
    }

    private static Student findStudentById(Module module, int studentId) {
        for (Student student : module.getStudents()) {
            if (studentId == student.getStudentId()) {
                return student;
            }
        }
        return null;
    }
}





# PLANT UML CODE 
@startuml
package ProjectB {
    enum Grade {
        A
        B
        C
        D
        F
    }

    class Mark {
        -markValue: int
        +Mark(markValue: int)
        +getMarkValue(): int
        +calculateGrade(): Grade
    }

    class Student {
        -studentId: int
        -name: String
        -marks: List<Mark>
        +Student(studentId: int, name: String)
        +getStudentId(): int
        +getName(): String
        +addMark(mark: Mark): void
        +getMarks(): List<Mark>
        +getGradeForModule(index: int): Grade
    }

    class Module {
        -moduleCode: int
        -moduleName: String
        -students: List<Student>
        +Module(moduleCode: int, moduleName: String)
        +getModuleCode(): int
        +getModuleName(): String
        +addStudent(student: Student): void
        +getStudents(): List<Student>
        +calculateStats(): void
    }

    class Solution {
        -scanner: Scanner
        -modules: List<Module>
        +main(args: String[]): void
        -showMenu(): void
        -addStudentToModule(): void
        -updateMarks(): void
        -displayGrades(): void
        -calculateModuleStats(): void
        -getIntInput(prompt: String): int
        -findModuleByCode(moduleCode: int): Module
        -findStudentById(module: Module, studentId: int): Student
    }

    Student --o Mark : contains
    Module --o Student : contains
    Solution --o Module : contains
}
@enduml

![Image](https://github.com/user-attachments/assets/edb412b1-9508-4d8d-b158-1e4e1243553d)

# USE CASE DIAGRAM

![PROJECTB](https://github.com/user-attachments/assets/5f176aa8-39be-42f1-90a6-17fe68adfd18)

# USE CASE DESCRIPTION

<img width="698" alt="Screenshot 2025-05-12 at 09 16 19" src="https://github.com/user-attachments/assets/cd596108-9eaf-4914-aa8a-459c05071c5d" />

<img width="692" alt="Screenshot 2025-05-12 at 09 16 37" src="https://github.com/user-attachments/assets/7b86d425-9fe7-4a1d-9c01-006a211ab099" />

<img width="690" alt="Screenshot 2025-05-12 at 09 16 43" src="https://github.com/user-attachments/assets/a8607124-fd2e-4ed0-959c-16ef981da230" />

<img width="683" alt="Screenshot 2025-05-12 at 09 16 50" src="https://github.com/user-attachments/assets/5ce418f6-558a-4398-b130-bfda7f60ed22" />

<img width="689" alt="Screenshot 2025-05-12 at 09 16 56" src="https://github.com/user-attachments/assets/5da19b57-ec9b-4e35-bd57-b1e5733dc457" />

<img width="689" alt="Screenshot 2025-05-12 at 09 17 06" src="https://github.com/user-attachments/assets/ec0b23e2-d4c7-4c70-a7a3-b9bdb376cc8b" />

<img width="686" alt="Screenshot 2025-05-12 at 09 17 13" src="https://github.com/user-attachments/assets/8eefd5e3-7e2a-428f-b225-48b36ec6e656" />

<img width="691" alt="Screenshot 2025-05-12 at 09 17 20" src="https://github.com/user-attachments/assets/989b1dac-a64e-4f95-9d6b-5079351fec45" />

<img width="690" alt="Screenshot 2025-05-12 at 09 17 25" src="https://github.com/user-attachments/assets/14c5fc61-ae5d-42c2-a939-f7a66bdb209f" />

<img width="691" alt="Screenshot 2025-05-12 at 09 17 32" src="https://github.com/user-attachments/assets/c852a104-ccc8-4ad9-81b3-f52b4a4f1c0c" />

# TESTING THE CODE VIDEO
https://drive.google.com/file/d/19si08NS8Oj9v3omP9WyywNqjc3Vbx2n0/view?usp=sharing

UNIT TEST in attached in the code