# DSA01 – Assignment 4 (CO4): Designing Reusable Class Hierarchies

## Student Details
* **Name:** [DHINESH KUMAR.G]
* **Register Number:** [192511487]
* **Course:** Object Oriented Programming with C++ (DSA01)
* **Course Outcome:** CO4 – Analyse and implement C++ applications using inheritance, types of inheritance, virtual base classes, abstract classes, pointers, and polymorphism
* **Repository Name:** `DSA01-[YourRegisterNumber]-Assignment4`

---

## Compiler & Environment Information
* **Compiler:** `g++` (GCC 13.x / check with `g++ --version`)
* **C++ Standard:** C++17 (`-std=c++17`)
* **Operating System:** [Ubuntu Linux / Windows WSL / macOS]

---

## Compilation & Execution Commands

### 1. Standard Build with Warnings (Tasks 1–6)
```bash
g++ -std=c++17 -Wall -Wextra program.cpp -o program
./program
```

### 2. Memory & Forensics Verification Build (Task 4)
```bash
g++ -std=c++17 -Wall -Wextra -g -fsanitize=address forensics.cpp -o forensics
./forensics
```

---

## Repository Structure & Task Summaries

| Folder | Task | Description & Result Summary |
| :--- | :--- | :--- |
| `Task01/` | **Class Design Review (6 Marks)** | Diagnosed 7 design flaws in `Professor`, `LabAssistant`, and `GuestFaculty`; redesigned into an encapsulated `Staff` inheritance hierarchy with UML diagram, 100-word defense, and `switch` alternative complexity analysis. |
| `Task02/` | **From Requirement to Hierarchy (8 Marks)** | Classified is-a vs. has-a relationships for University People Management, resolved the `TeachingAssistant` diamond problem using `virtual` base classes, built the inheritance access visibility table, and verified output prediction (`Person Student Staff TA`). |
| `Task03/` | **Constructors & Member Classes (9 Marks)** | Implemented initializer lists for virtual base `Person` and member classes (`Address`, `Course`), traced construction/destruction order, verified `Car` output prediction (`Vehicle Engine Car | ~Car ~Engine ~Vehicle`), and completed `Student` TODO code (`192311001 Kavya (19) Salem-636001`). |
| `Task04/` | **Pointers to Derived Classes: Forensics (7 Marks)** | Identified missing `virtual` rate, memory leak from non-virtual `~Account()`, and object slicing; proved defects via AddressSanitizer (`-fsanitize=address`); repaired the hierarchy; and verified output prediction (`3.5 4 3.5`). |
| `Task05/` | **Pointers to Objects & `this` Pointer (7 Marks)** | Demonstrated 4 ways to access `Cart` objects, implemented array-of-pointers max-total search, completed `add()` and `setDiscount()` method chaining (`324.00`), and compared `std::vector<Cart>` vs. pointer arrays. |
| `Task06/` | **Design Challenge: Vehicle Rental Fleet (13 Marks)** | Designed and implemented an extensible abstract `Vehicle` hierarchy (Bicycle, TwoWheeler, Car, ElectricCar) with SIMATS pseudocode for rent/return, demonstrated late-fee calculation, and added `ElectricBus` with zero modifications to existing classes. |

---

## Verification & Submission Checklist
- [x] Every C++ program compiled cleanly with `g++ -std=c++17 -Wall -Wextra` and executed without errors.
- [x] Output predictions documented prior to running the programs, with post-run differences explained.
- [x] Separate folders maintained for `Task01` through `Task06` containing source files, UML diagrams, pseudocode, and terminal output screenshots.
- [x] Progressive Git commits recorded (at least one commit per task).
