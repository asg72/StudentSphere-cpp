```markdown
# 🎓 StudentSphere

[![C++](https://img.shields.io/badge/C%2B%2B-11%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Build](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge)]()

*A modular, console-based Student & Grade Management System built with Object-Oriented C++*

[Features](#-features) • [Architecture](#%EF%B8%8F-architecture) • [Quick Start](#-quick-start) • [Usage](#-usage) • [Code Structure](#-code-structure) • [Roadmap](#%EF%B8%8F-roadmap)

---

## ✨ Features

| 🎓 Student & Grade Management | 🛠️ Technical Excellence |
| :--- | :--- |
| ➕ **Add Student Profiles:** Capture ID, name, age, and subject scores | 🧬 **Virtual Inheritance:** Resolves the diamond problem across base and derived classes |
| 📊 **Subject Grade Tracking:** Dedicated scoring for Math, Physics, and Chemistry | 🛡️ **Input Sanitization:** Range-checked grade loops (`0–100`) and stream error recovery |
| 🔍 **Instant ID Lookup:** Search and display individual student records by ID | 📦 **STL Containers:** Dynamic parallel `std::vector` storage for scalable records |
| 🗑️ **Confirmed Deletion:** Safe record removal with `Y/N` verification prompts | 🖥️ **Interactive CLI:** Clean, loop-driven console menu interface |

---

## 🏗️ Architecture

```text
                ┌─────────────────────┐
                │   📚 Student Class  │
                │  (ID, Name, Age)    │
                └──────────┬──────────┘
                           │ virtual public
                           ▼
                ┌─────────────────────┐
                │   📝 Grades Class   │
                │ (Math, Phys, Chem)  │
                └──────────┬──────────┘
                           │ public + virtual Student
                           ▼
                ┌─────────────────────┐
                │  🖥️ Display Class   │
                │ (CRUD & Reporting)  │
                └──────────┬──────────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
  ➕ Add Record     🔍 Search by ID   🗑️ Delete Record

```

---

## 🔧 Core Components

| Component | Description | Key Methods |
| --- | --- | --- |
| **📚 `Student**` | Base class managing core student identity details | `stuInfo()` |
| **📝 `Grades**` | Virtually inherits `Student` to store and validate subject marks | `setGrade()` |
| **🖥️ `Display**` | Combines `Student` and `Grades` to handle full CRUD operations | `Info()`, `getInfo()`, `searchById()`, `deleteStudentInfo()` |
| **🎮 `Menu / Main**` | Controls user navigation, input validation, and program lifecycle | `menu()`, `main()` |

---

## 🚀 Quick Start

### Prerequisites

Ensure you have a C++ compiler with C++11 support or later installed:

```bash
g++ --version

```

### 📦 Installation & Compilation

```bash
# Clone the repository
git clone [https://github.com/asg72/Library-Management-cpp.git](https://github.com/asg72/Library-Management-cpp.git)

# Navigate to the project directory
cd Library-Management-cpp

# Compile the application
g++ -std=c++11 -o studentsphere StudentSphere.cpp

# Run StudentSphere
./studentsphere

```

---

## 📖 Usage

### 🎮 Interactive Menu

```text
┌──────────────────────────────────────┐
│           🎓 StudentSphere           │
├──────────────────────────────────────┤
│  1. ➕ Add Student Info              │
│  2. 📋 Display all Student Info      │
│  3. 🔍 Get info by student Id        │
│  4. 🗑️  Delete Student Info          │
│  5. 🚪 Exit                          │
└──────────────────────────────────────┘

```

### 💡 Example Workflow

```text
// 1. Adding a new student
Enter your choice: 1

Enter details for student:
Enter Student Id: 101
Enter Student name: Aarav
Enter Student age: 20
Enter Math grades (0-100): 92
Enter Physic grades (0-100): 88
Enter Chemistry grades (0-100): 90
Successfully added!

// 2. Searching for a student by ID
Enter your choice: 3

Enter Student ID to search: 101
Student found:
Name: Aarav, Age: 20
Grades - Math: 92, Physic: 88, Chemistry: 90

```

---

## 🧬 Code Structure

### 📁 Project Structure

```text
StudentSphere/
├── 📄 StudentSphere.cpp      # Complete OOP source code & CLI loop
├── 📖 README.md              # Project documentation
└── 📜 LICENSE                # MIT License

```

### 🏗️ Class Hierarchy

```text
📚 Student (Base Class)
├── 🔒 Protected Members
│   ├── vector<string> names
│   ├── vector<int> ages
│   └── vector<int> ids
└── 🔓 Public Methods
    └── ➕ void stuInfo()

📝 Grades : virtual public Student
├── 🔒 Protected Members
│   ├── vector<int> math
│   ├── vector<int> physic
│   └── vector<int> chemistry
└── 🔓 Public Methods
    └── 📊 void setGrade()

🖥️ Display : virtual public Student, public Grades
└── 🔓 Public Methods
    ├── ➕ void Info()
    ├── 📋 void getInfo()
    ├── 🔍 void searchById(int id)
    └── 🗑️ void deleteStudentInfo(int id)

```

---

## 🚀 Advanced Features

### 🧬 Diamond-Safe Virtual Inheritance

Prevents duplicate base subobjects when combining student profile data and subject grades inside `Display`:

```cpp
class Grades : virtual public Student { ... };
class Display : virtual public Student, public Grades { ... };

```

### 🛡️ Bounded Grade Validation & Stream Recovery

Enforces valid `0–100` score boundaries and recovers gracefully from non-numeric menu inputs:

```cpp
do {
    cout << "Enter Math grades (0-100):\n";
    cin >> m;
    cin.ignore();
} while (m < 0 || m > 100);

```

### 🗑️ Synchronized Multi-Vector Deletion

Prompts for explicit user confirmation before erasing matching indices across all six parallel vectors:

```cpp
if (choice == 'y' || choice == 'Y') {
    ids.erase(ids.begin() + i);
    names.erase(names.begin() + i);
    ages.erase(ages.begin() + i);
    math.erase(math.begin() + i);
    physic.erase(physic.begin() + i);
    chemistry.erase(chemistry.begin() + i);
}

```

---

## 🗺️ Roadmap

### 📅 Version 2.0 - Coming Soon!

* [ ] 🗃️ **File Persistence:** Save and load student records automatically using CSV/text files
* [ ] 🧮 **GPA & Percentage Engine:** Auto-calculate total marks, percentage, and letter grades
* [ ] 🔄 **Update Student Records:** Edit existing student details or subject scores by ID
* [ ] 🔒 **Duplicate ID Guard:** Prevent registering multiple students with the same ID

### 🎨 Version 1.x Enhancements

* [ ] 📝 **Full Name Support:** Switch to `getline()` to allow multi-word student names with spaces
* [ ] 📈 **Leaderboard & Sorting:** Sort students by total score, subject marks, or ID
* [ ] 🧱 **Encapsulated Struct/Object Model:** Refactor parallel vectors into a unified `StudentRecord` model

---

## 🤝 Contributing

Contributions are welcome!

1. **Fork** the repository
2. **Create** your feature branch (`git checkout -b feature/gpa-calculator`)
3. **Commit** your changes (`git commit -m 'Add GPA calculation feature'`)
4. **Push** to the branch (`git push origin feature/gpa-calculator`)
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the LICENSE file for details.

```

<ElicitationsGroup message="Want to upgrade StudentSphere or polish your GitHub repo next?">
  <Elicitation label="Upgrade StudentSphere.cpp with GPA calculation and full-name input" query="Refactor StudentSphere.cpp to support full names with spaces using getline, prevent duplicate student IDs, and calculate average percentage and grade."/>
  <Elicitation label="Add file persistence so student records save between runs" query="Add C++ fstream file saving and loading to StudentSphere.cpp so student records persist automatically."/>
  <Elicitation label="Write strong resume bullet points for my C++ OOP projects" query="Write ATS-friendly resume bullet points for my StudentSphere and Library Management System C++ projects."/>
</ElicitationsGroup>

```
