#include <iostream>
#include <vector>
#include <string>
#include <fstream>
#include <iomanip>

using namespace std;

// Requirement 5.1: Student Management Structure
class Student {
public:
    string indexNumber;
    string name;

    Student(string id = "", string n = "") : indexNumber(id), name(n) {}
};

// Requirement 5.2: Session Management
class AttendanceSystem {
private:
    vector<Student> students;
    const string MASTER_FILE = "students.txt";

public:
    AttendanceSystem() { loadStudentsFromFile(); }

    void loadStudentsFromFile() {
        ifstream file(MASTER_FILE);
        string id, name;
        while (file >> id >> ws && getline(file, name)) {
            students.push_back(Student(id, name));
        }
        file.close();
    }

    void registerStudent() {
        string id, name;
        cout << "Enter Index Number: "; cin >> id;
        cout << "Enter Full Name: "; cin.ignore(); getline(cin, name);
        students.push_back(Student(id, name));
        
        ofstream file(MASTER_FILE, ios::app);
        file << id << " " << name << endl;
        file.close();
        cout << "Student Registered Successfully!\n";
    }

    void viewAllStudents() {
        cout << "\n--- Registered Students ---\n";
        for (const auto& s : students) {
            cout << s.indexNumber << " | " << s.name << endl;
        }
    }

    // Requirement 5.3: Reports and Summary
    void markAttendance() {
        if (students.empty()) {
            cout << "No students registered yet!\n";
            return;
        }

        string course, date;
        cout << "Course Code: "; cin >> course;
        cout << "Date (YYYY-MM-DD): "; cin >> date;

        string fileName = "session_" + course + "_" + date + ".txt";
        ofstream sessionFile(fileName);
        
        int p = 0, a = 0, l = 0;
        cout << "\nMarking: [P]resent, [A]bsent, [L]ate\n";

        for (const auto& s : students) {
            char status;
            cout << s.name << " (" << s.indexNumber << "): "; cin >> status;
            status = toupper(status);
            
            sessionFile << s.indexNumber << " " << status << endl;
            if (status == 'P') p++;
            else if (status == 'A') a++;
            else if (status == 'L') l++;
        }

        sessionFile.close();
        cout << "\n--- Summary ---\nPresent: " << p << " | Absent: " << a << " | Late: " << l << endl;
        cout << "Session saved to " << fileName << endl;
    }
};

int main() {
    AttendanceSystem system;
    int choice;

    while (true) {
        cout << "\n--- EEE227 DIGITAL ATTENDANCE SYSTEM ---\n";
        cout << "1. Register Student\n2. View All Students\n3. Create Session & Mark Attendance\n4. Exit\nChoice: ";
        cin >> choice;

        if (choice == 4) break;

        switch (choice) {
            case 1: system.registerStudent(); break;
            case 2: system.viewAllStudents(); break;
            case 3: system.markAttendance(); break;
            default: cout << "Invalid Selection.\n";
        }
    }
    return 0;
}
