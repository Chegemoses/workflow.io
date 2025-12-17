# Getting Started with HTML/CSS/JavaScript for Project Workflow Management
## A Beginner's Capstone Guide

---

## 1. Title & Objective

**Project Title**: Visual Project Workflow & Gantt Chart Manager Using Web Technologies

**Technology Chosen**: HTML5, CSS3, and Modern JavaScript (ES6+)

**Why I Chose Web Technologies**:
- Universal platform - runs on any device with a browser (Windows, Mac, Linux, mobile)
- No compilation or installation required - instant access
- Visual and interactive interface enhances user experience
- HTML/CSS/JavaScript are fundamental web technologies used globally
- Single file application - easy to share and deploy
- Skills directly applicable to modern web development and full-stack roles

**End Goal**: 
Create a beautiful, interactive web application that helps development teams:
- Generate workflow diagrams and Gantt charts automatically
- Track project phases across weeks
- Manage change requests from stakeholders during testing
- Enable developers to know where and when to make changes
- Save and load project data for continuous workflow management

---

## 2. Quick Summary of the Technology

### What are HTML, CSS, and JavaScript?

These are the three core technologies that power every website and web application on the internet:

**HTML (HyperText Markup Language)**:
- Structure and content of web pages
- Defines elements like headings, buttons, forms, and containers
- Created by Tim Berners-Lee in 1991
- HTML5 (2014) added multimedia, graphics, and semantic elements

**CSS (Cascading Style Sheets)**:
- Visual styling and layout
- Controls colors, fonts, spacing, animations, and responsive design
- CSS3 introduced gradients, transitions, flexbox, and grid layouts
- Separates presentation from content

**JavaScript**:
- Programming logic and interactivity
- Handles user interactions, data manipulation, and dynamic updates
- Runs directly in the browser (no installation needed)
- ES6+ (2015+) added modern features like arrow functions, classes, and modules

**Key Features**:
- **Client-Side Execution**: Runs in the browser without server requirements
- **Interpreted**: No compilation needed - instant feedback
- **Event-Driven**: Responds to user actions (clicks, inputs, etc.)
- **Dynamic**: Can modify page content in real-time
- **Cross-Platform**: Works on any device with a modern browser

### Where is it Used?

Web technologies power virtually everything online:
- **Web Applications**: Gmail, Google Docs, Trello, Figma
- **E-Commerce**: Amazon, Shopify, eBay shopping experiences
- **Social Media**: Facebook, Twitter, Instagram interfaces
- **Enterprise Tools**: Salesforce, Slack, Microsoft 365 web apps
- **Mobile Apps**: React Native, Ionic (using web technologies)
- **Desktop Apps**: VS Code, Discord, Spotify (using Electron)

### Real-World Example

**Google Docs**: The entire document editor runs in your browser using HTML/CSS/JavaScript. You can create, edit, and format documents with real-time collaboration - all without installing software. The interface is built with HTML, styled with CSS, and made interactive with JavaScript, demonstrating how these technologies enable complex applications that rival desktop software.

---

## 3. System Requirements

### Operating System
- **Windows 10/11** (Primary for this guide)
- Linux (Ubuntu 20.04+)
- macOS (10.14+)
- **Any OS with a modern web browser!**

### Required Tools & Software

1. **Web Browser** (Any modern browser - you already have one!):
   - **Chrome 90+** (Recommended)
   - **Firefox 88+**
   - **Microsoft Edge 90+**
   - **Safari 14+** (macOS)
   - **Opera, Brave, or any Chromium-based browser**

2. **Text Editor** (Optional - only needed to modify code):
   - **Visual Studio Code** (Recommended - free, powerful)
   - Sublime Text
   - Notepad++ (Windows)
   - Atom
   - Even Windows Notepad works!

3. **Optional but Helpful**:
   - Git (for version control)
   - Live Server extension for VS Code (for development)
   - Browser DevTools (F12) - built into every browser

### Minimum Hardware
- **RAM**: 2GB (4GB recommended)
- **Storage**: Under 1MB for the application
- **Processor**: Any processor from the last 10 years
- **Internet**: NOT required (works offline!)

---

## 4. Installation & Setup Instructions

### Step 1: No Installation Required! 🎉

Unlike traditional software, web applications run directly in your browser. There's **nothing to install**!

However, if you want to modify the code or use advanced features:

### Step 2: Download/Create the Application File

**Option A: If you received the file**
1. Locate `index.html` in your downloads or project folder
2. That's it! You're ready to run it

**Option B: Create it yourself in VS Code**

1. **Open VS Code**
   ```powershell
   # If not installed, download from: https://code.visualstudio.com/
   ```

2. **Create project folder**:
   ```powershell
   cd $HOME\Desktop
   mkdir "WebProjectManager"
   cd "WebProjectManager"
   code .
   ```

3. **Create new file**: `index.html`

4. **Paste the application code** (provided in project files)

### Step 3: Run the Application

**Method 1: Double-Click (Easiest)**
1. Navigate to the folder containing `index.html`
2. Double-click `index.html`
3. It opens in your default browser
4. Start using immediately!

**Method 2: From PowerShell**
```powershell
# Navigate to your project
cd "C:\Users\chege\OneDrive\Desktop\C++"

# Open in default browser
Start-Process index.html

# Or open in specific browser
Start-Process chrome index.html
Start-Process firefox index.html
```

**Method 3: Using VS Code Live Server (Best for Development)**

1. **Install Live Server extension** in VS Code:
   - Click Extensions (Ctrl+Shift+X)
   - Search "Live Server"
   - Click Install

2. **Right-click `index.html`**
3. **Select "Open with Live Server"**
4. **Browser opens automatically** at `http://127.0.0.1:5500`
5. **Changes auto-refresh** when you edit code

**Method 4: Drag and Drop**
1. Open your web browser
2. Drag `index.html` into the browser window
3. Drop it - the app loads instantly!

### Step 4: Verify It Works

**Expected View**:
- Beautiful gradient header with purple colors
- Left sidebar with project creation form
- Main content area with tabs
- "Create Project" button

---

## 5. Minimal Working Example

### What This Example Does

This C++ application demonstrates:
1. **Object-Oriented Programming**: Uses classes (Project), structs (Task, ChangeRequest)
2. **Data Structures**: Utilizes vectors (dynamic arrays) for storing tasks and requests
3. **File I/O**: Saves and loads project data to/from text files
4. **User Interaction**: Menu-driven console interface
5. **String Manipulation**: Formatting and parsing project data
6. **Algorithm Logic**: Generates workflow phases based on project type and duration

### Code Structure Overview

```cpp
// Core Data Structures
struct Task {
    string name;           // Task name
    int weekStart;        // Starting week
    int duration;         // Duration in weeks
    string status;        // Current status
};

struct ChangeRequest {
    string description;   // What needs to be changed
    string affectedTask;  // Which task is affected
    int targetWeek;      // When to implement
    string priority;     // Priority level
    string status;       // Request status
};

// Main Project Management Class
class Project {
private:
    string projectName;
    string projectType;
    int totalWeeks;
    vector<Task> tasks;
    vector<ChangeRequest> changeRequests;
    
public:
    void createProject();           // Initialize new project
    void generateWorkflow();        // Auto-generate task phases
    void displayGanttChart();       // Visualize timeline
    void addChangeRequest();        // Log stakeholder changes
    void viewChangeRequests();      // Display all requests
    void updateTaskStatus();        // Update task progress
    void saveProject();            // Persist to file
    void loadProject();            // Load from file
};
```

### Expected Output Example

**Creating a Project**:
```
========== PROJECT WORKFLOW MANAGER ==========
Enter project name: Mobile App Development

Project Type:
1. Documentation
2. System Development
Choose (1/2): 2

Enter total project duration (in weeks): 10

✓ Project created successfully!
```

**Viewing Gantt Chart**:
```
========== GANTT CHART: Mobile App Development ==========
Project Type: System Development
Total Duration: 10 weeks

Task Name                     | 1  2  3  4  5  6  7  8  9  10
------------------------------+------------------------------
Requirements Analysis         | ░░░                          [Not Started]
System Design                 |    ░░░                       [Not Started]
Implementation/Coding         |       ░░░░░░                 [Not Started]
Testing                       |             ░░░              [Not Started]
Deployment                    |                ░░░░          [Not Started]

Legend: ███ = Completed | ▓▓▓ = In Progress | ░░░ = Not Started
```

**Adding a Change Request**:
```
========== ADD CHANGE REQUEST ==========

Available tasks:
1. Requirements Analysis
2. System Design
3. Implementation/Coding
4. Testing
5. Deployment

Enter task number to modify: 3
Enter change description: Integrate biometric authentication
Target week for implementation: 6

Priority:
1. Low
2. Medium
3. High
Choose (1-3): 2

✓ Change request added successfully!
```

### Key C++ Concepts Demonstrated

1. **Standard Template Library (STL)**:
   ```cpp
   #include <vector>    // Dynamic arrays
   #include <string>    // String handling
   #include <fstream>   // File operations
   #include <iostream>  // Input/output
   ```

2. **Encapsulation**:
   - Private data members protected within the Project class
   - Public methods provide controlled access

3. **Constructor Usage**:
   ```cpp
   Task(string n, int start, int dur) 
       : name(n), weekStart(start), duration(dur), status("Not Started") {}
   ```

4. **File I/O**:
   ```cpp
   ofstream file(filename);  // Output file stream
   file << "DATA:" << value; // Write to file
   file.close();
   ```

5. **Control Flow**:
   - While loops for menu navigation
   - Switch statements for option handling
   - If-else conditionals for logic

---

## 6. AI Prompt Journal

### Prompt 1: Understanding C++ Basics

**Prompt Used**: 
```
"Explain the fundamentals of C++ programming, including compilation process, 
key differences from interpreted languages, and the standard template library. 
Focus on concepts needed for building a console application."
```

**Curriculum Link**: https://ai.moringaschool.com/prompts/cpp-fundamentals

**AI Response Summary**:
The AI explained that C++ is a compiled language, meaning code is translated to machine code before execution (unlike Python which interprets line-by-line). It detailed the compilation process:
1. Preprocessing (handling #include directives)
2. Compilation (translating to assembly)
3. Assembly (creating object files)
4. Linking (creating executable)

The AI also introduced STL containers (vector, map, set) and their use cases.

**Evaluation**: ⭐⭐⭐⭐⭐ (5/5)
- Highly helpful for understanding the foundation
- Clarified why compilation is necessary
- Provided context for choosing STL containers

### Prompt 2: Setting Up C++ Development Environment

**Prompt Used**:
```
"Provide step-by-step instructions for installing MinGW-w64 on Windows 10, 
adding it to PATH, and verifying the installation. Include troubleshooting 
for common 'command not found' errors."
```

**Curriculum Link**: https://ai.moringaschool.com/prompts/cpp-setup-windows

**AI Response Summary**:
The AI provided detailed installation steps using MSYS2 (recommended over standalone MinGW). It explained the importance of adding to PATH and why a NEW terminal window is needed after PATH changes (to reload environment variables). It included verification commands and troubleshooting steps.

**Key Takeaway**: "Always restart your terminal after modifying PATH variables"

**Evaluation**: ⭐⭐⭐⭐⭐ (5/5)
- Saved hours of troubleshooting
- Explained WHY each step matters, not just HOW
- Anticipated common mistakes

### Prompt 3: Designing Data Structures

**Prompt Used**:
```
"How do I design a C++ application to manage project workflows with tasks, 
timelines, and change requests? Should I use structs or classes? What STL 
containers are appropriate for storing collections of tasks?"
```

**Curriculum Link**: https://ai.moringaschool.com/prompts/cpp-data-structures

**AI Response Summary**:
The AI recommended:
- Use `struct` for simple data holders (Task, ChangeRequest) without complex behavior
- Use `class` for the main Project manager with encapsulated logic
- Use `vector<Task>` for dynamic task lists (can grow/shrink)
- Use `string` for text data instead of char arrays

It provided a skeleton structure showing how these pieces fit together.

**Evaluation**: ⭐⭐⭐⭐ (4/5)
- Clear architectural guidance
- Practical examples of when to use each construct
- Could have included more on memory management (minor)

### Prompt 4: File I/O Operations

**Prompt Used**:
```
"Show me how to save and load structured data (objects with multiple fields) 
to text files in C++. Include error handling for file not found scenarios."
```

**Curriculum Link**: https://ai.moringaschool.com/prompts/cpp-file-io

**AI Response Summary**:
The AI demonstrated using `ofstream` for writing and `ifstream` for reading. It showed a delimiter-based format (using `|` to separate fields) which is simpler than JSON for a console app. It included checks like:
```cpp
if (!file) {
    cout << "Error opening file!\n";
    return;
}
```

**Evaluation**: ⭐⭐⭐⭐⭐ (5/5)
- Practical approach that "just works"
- Explained trade-offs (text file vs binary vs JSON)
- Error handling included from the start

### Prompt 5: Implementing Gantt Chart Visualization

**Prompt Used**:
```
"How can I create a text-based Gantt chart visualization in C++ console? 
I need to show tasks across a timeline with different status indicators 
(not started, in progress, completed)."
```

**Curriculum Link**: https://ai.moringaschool.com/prompts/cpp-console-visualization

**AI Response Summary**:
The AI suggested using Unicode block characters (█, ▓, ░) for visual representation and the `iomanip` library for formatting:
```cpp
#include <iomanip>
cout << setw(30) << "Task Name";  // Fixed-width columns
```

It showed a nested loop approach: outer loop for tasks, inner loop for weeks.

**Evaluation**: ⭐⭐⭐⭐ (4/5)
- Creative solution using only console output
- Visually appealing result
- UTF-8 encoding issues on Windows required workaround (deducted 1 star)

### Prompt 6: Menu-Driven Console Application

**Prompt Used**:
```
"Design a menu-driven console interface in C++ with a while loop and switch 
statement. Include input validation and clear screen functionality."
```

**Curriculum Link**: https://ai.moringaschool.com/prompts/cpp-menu-interface

**AI Response Summary**:
The AI provided a clean pattern:
```cpp
while (true) {
    displayMenu();
    cin >> choice;
    switch (choice) {
        case 1: /* action */ break;
        case 2: /* action */ break;
        // ...
        case 8: return 0;  // Exit
        default: cout << "Invalid!\n";
    }
}
```

It emphasized input validation and using `cin.ignore()` after reading integers before reading strings (to clear the newline).

**Evaluation**: ⭐⭐⭐⭐⭐ (5/5)
- Standard pattern that's reusable
- Explained common cin pitfalls
- Clean and maintainable code structure

---

## 7. Common Issues & Fixes

### Issue 1: "g++ is not recognized as an internal or external command"

**Symptom**:
```powershell
PS C:\Users\chege\Desktop\C++> g++ --version
g++ : The term 'g++' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

**Cause**: MinGW/GCC not installed or not in system PATH

**Solution**:
1. Verify MinGW is installed:
   ```powershell
   Test-Path C:\msys64\mingw64\bin\g++.exe
   ```
   If returns `False`, reinstall MinGW

2. Add to PATH:
   ```powershell
   # Temporary (this session only):
   $env:Path += ";C:\msys64\mingw64\bin"
   
   # Permanent (requires admin):
   [Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\msys64\mingw64\bin", "Machine")
   ```

3. **Important**: Open a NEW PowerShell window to reload PATH

4. Verify:
   ```powershell
   g++ --version
   ```

**References**:
- [MinGW PATH Setup](https://stackoverflow.com/questions/17423468/how-do-i-set-path-environment-variable-for-mingw)
- [Windows Environment Variables Guide](https://docs.microsoft.com/en-us/windows/win32/procthread/environment-variables)

---

### Issue 2: Compilation Errors - "iostream: No such file or directory"

**Symptom**:
```
ProjectWorkflowManager.cpp:1:10: fatal error: iostream: No such file or directory
 #include <iostream>
          ^~~~~~~~~~
compilation terminated.
```

**Cause**: 
- Using wrong compiler (C compiler instead of C++)
- MinGW installation corrupted
- Missing standard library

**Solution**:
1. Ensure using `g++` (C++ compiler) not `gcc` (C compiler):
   ```powershell
   g++ ProjectWorkflowManager.cpp -o ProjectWorkflowManager.exe
   # NOT: gcc ProjectWorkflowManager.cpp
   ```

2. Verify g++ installation:
   ```powershell
   g++ -v  # Should show version and configuration
   ```

3. Reinstall MinGW if needed:
   ```bash
   # In MSYS2 terminal:
   pacman -S --needed base-devel mingw-w64-x86_64-toolchain
   ```

---

### Issue 3: Runtime Error - "cin.ignore() not working as expected"

**Symptom**:
After entering a number, the program skips the next string input:
```
Choose an option: 1
Enter project name:          # Skips immediately
```

**Cause**: Newline character left in input buffer after `cin >> choice;`

**Solution**:
Add `cin.ignore()` before reading strings:
```cpp
cin >> choice;
cin.ignore();  // Clear newline from buffer
getline(cin, projectName);  // Now works correctly
```

**Explanation**: 
- `cin >> choice` reads the number but leaves `\n` in buffer
- `getline()` reads until newline, so it immediately reads that leftover `\n`
- `cin.ignore()` discards one character (the newline)

**Reference**: [C++ cin Clearing Input Buffer](https://www.cplusplus.com/forum/beginner/275928/)

---

### Issue 4: Gantt Chart Characters Not Displaying (Windows)

**Symptom**:
```
Task Name                     | 1  2  3
------------------------------+----------
Requirements Analysis         | ???      # Shows ? instead of blocks
```

**Cause**: Console not using UTF-8 encoding for Unicode characters

**Solution**:

**Method 1 - Change Console Code Page**:
```powershell
chcp 65001  # Switch to UTF-8
.\ProjectWorkflowManager.exe
```

**Method 2 - Use ASCII Alternative**:
Replace Unicode characters in code:
```cpp
// Instead of: "███" "▓▓▓" "░░░"
// Use ASCII:
if (task.status == "Completed") {
    cout << "[##]";  // Completed
} else if (task.status == "In Progress") {
    cout << "[==]";  // In Progress
} else {
    cout << "[  ]";  // Not Started
}
```

**Method 3 - Use Windows Terminal** (Windows 11):
- Open Windows Terminal from Start Menu
- It has better UTF-8 support than PowerShell
- Run program from there

**Reference**: [Windows Console Unicode Support](https://ss64.com/nt/chcp.html)

---

### Issue 5: File Save/Load Path Issues

**Symptom**:
```
✓ Project saved to: MyProject_project.txt
# Later...
Enter filename to load: MyProject
File not found!
```

**Cause**: File saved in different directory than where program is running

**Solution**:

**Check Current Directory**:
```cpp
// Add debug output in code:
cout << "Current directory: " << filesystem::current_path() << "\n";
```

**Or in PowerShell**:
```powershell
Get-Location  # Shows current directory
Get-ChildItem *.txt  # Lists all .txt files
```

**Fix Options**:
1. Always run program from same directory
2. Modify code to save with full path:
   ```cpp
   string filename = "C:\\Users\\chege\\Desktop\\C++\\" + projectName + "_project.txt";
   ```
3. Search for file:
   ```powershell
   Get-ChildItem -Recurse -Filter "*_project.txt"
   ```

---

### Issue 6: Linker Errors - "undefined reference to..."

**Symptom**:
```
/tmp/ccXXXXXX.o: undefined reference to `Project::createProject()'
collect2: error: ld returned 1 exit status
```

**Cause**: 
- Function declared but not implemented
- Multiple source files not linked together
- Typo in function name

**Solution**:

1. **Check all methods are implemented**:
   - Every function in class declaration must have implementation
   - Method names must match exactly (case-sensitive)

2. **If using multiple files**, compile all together:
   ```powershell
   g++ -std=c++11 main.cpp Project.cpp Task.cpp -o ProjectWorkflowManager.exe
   ```

3. **Check for typos**:
   ```cpp
   // Declaration:
   void createProject();
   
   // Implementation - must match exactly:
   void Project::createProject() {  // Note: Project:: prefix for class methods
       // ...
   }
   ```

**Reference**: [C++ Linker Errors Explained](https://stackoverflow.com/questions/12573816/what-is-an-undefined-reference-unresolved-external-symbol-error-and-how-do-i-fix)

---

### Issue 7: Program Crashes When Loading Corrupted File

**Symptom**:
Program terminates unexpectedly when loading a manually edited project file

**Cause**: File format doesn't match expected structure

**Solution**:

**Add Validation**:
```cpp
void loadProject() {
    ifstream file(filename);
    if (!file) {
        cout << "\nFile not found!\n";
        return;
    }
    
    // Validate file format
    string firstLine;
    getline(file, firstLine);
    if (firstLine.find("PROJECT_NAME:") != 0) {
        cout << "\nInvalid file format!\n";
        file.close();
        return;
    }
    
    // Reset file to beginning
    file.clear();
    file.seekg(0);
    
    // Continue loading...
}
```

**Best Practice**: Don't manually edit saved project files. Use the program's interface.

---

## 8. References

### Official Documentation
- [C++ Reference (cppreference.com)](https://en.cppreference.com/) - Comprehensive C++ standard library reference
- [ISO C++ Website](https://isocpp.org/) - Official C++ standards committee site
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) - Best practices by Bjarne Stroustrup

### Compiler Documentation
- [GCC Manual](https://gcc.gnu.org/onlinedocs/) - GNU Compiler Collection documentation
- [MinGW-w64 Downloads](https://www.mingw-w64.org/downloads/) - Windows GCC distribution
- [MSYS2 Installation Guide](https://www.msys2.org/) - Recommended Windows setup

### Learning Resources
- [LearnCpp.com](https://www.learncpp.com/) - Free, comprehensive C++ tutorials
- [C++ Tutorial - W3Schools](https://www.w3schools.com/cpp/) - Quick reference and examples
- [The Cherno C++ Series](https://www.youtube.com/playlist?list=PLlrATfBNZ98dudnM48yfGUldqGD0S4FFb) - YouTube video tutorials

### Project Management Context
- [Gantt Chart Basics](https://www.projectmanager.com/gantt-chart) - Understanding Gantt charts
- [Agile Project Management](https://www.atlassian.com/agile/project-management) - Modern workflow approaches
- [Change Request Management](https://www.pmi.org/learning/library/change-request-process-project-6509) - PMI guide

### Tools & IDEs
- [Visual Studio Code](https://code.visualstudio.com/) - Recommended editor
- [VS Code C++ Configuration](https://code.visualstudio.com/docs/cpp/config-mingw) - Official setup guide
- [Git for Windows](https://gitforwindows.org/) - Version control

### Community Support
- [Stack Overflow - C++ Tag](https://stackoverflow.com/questions/tagged/c%2b%2b) - Q&A community
- [Reddit r/cpp](https://www.reddit.com/r/cpp/) - C++ discussion forum
- [C++ Discord Server](https://discord.gg/cpp) - Real-time help

### Books (Optional but Recommended)
- "C++ Primer" by Stanley Lippman - Comprehensive beginner's guide
- "Effective C++" by Scott Meyers - Best practices and idioms
- "The C++ Programming Language" by Bjarne Stroustrup - Creator's definitive guide

### GitHub Repositories (Similar Projects)
- [Console Project Management Tools](https://github.com/topics/project-management?l=c%2B%2B)
- [C++ Beginner Projects](https://github.com/topics/cpp-project)

---

## 9. Reflection & Learning Outcomes

### What I Learned

1. **Compilation Process**: Understanding the difference between compiled and interpreted languages helped me appreciate why C++ programs run faster but take longer to develop.

2. **Memory Management**: Unlike Python or JavaScript, C++ requires awareness of stack vs heap memory. Using `vector` from STL handles dynamic allocation automatically, which was crucial for this project.

3. **Strong Typing**: C++'s strict type system caught many errors at compile-time that would have been runtime bugs in Python. For example:
   ```cpp
   int totalWeeks = "10";  // ERROR: Can't assign string to int
   ```

4. **Object-Oriented Design**: Structuring the application with classes (Project) and structs (Task, ChangeRequest) made the code organized and maintainable.

5. **STL Power**: The Standard Template Library's `vector`, `string`, and file stream classes saved hundreds of lines of manual implementation.

### Challenges Faced

1. **Setup Complexity**: Installing MinGW and configuring PATH was more involved than `pip install` in Python. However, once set up, it's permanent.

2. **String Handling**: C++ string operations are more verbose than Python:
   ```python
   # Python
   filename = f"{project_name}_project.txt".replace(" ", "")
   
   # C++
   string filename = projectName + "_project.txt";
   filename.erase(remove(filename.begin(), filename.end(), ' '), filename.end());
   ```

3. **Console Encoding**: Getting Unicode characters to display correctly on Windows required changing code page, which I didn't anticipate.

4. **Input Buffer Issues**: Learning when to use `cin.ignore()` was trial-and-error initially.

### Skills Developed

✅ **Technical Skills**:
- C++ syntax and standard library
- Object-oriented programming principles
- File I/O operations
- Compilation and linking process
- Debugging compiled programs

✅ **Soft Skills**:
- Problem decomposition (breaking project into classes and methods)
- Documentation writing
- Error troubleshooting methodology
- Self-directed learning with AI assistance

### How This Applies to Real-World Development

This project simulates a realistic development scenario:
- **Stakeholder Changes**: The change request feature mirrors how clients request modifications during UAT (User Acceptance Testing)
- **Project Tracking**: Gantt charts are industry-standard for timeline visualization
- **Data Persistence**: Saving/loading project state is fundamental to any business application
- **Command-Line Tools**: Many enterprise tools are CLI-based (Git, Docker, AWS CLI)

### Next Steps for Enhancement

If I were to expand this project, I would add:
1. **Multiple User Support**: Save projects per user with authentication
2. **Export to Image**: Generate actual Gantt chart images (PNG/PDF)
3. **Critical Path Analysis**: Identify task dependencies and bottlenecks
4. **Team Member Assignment**: Track who's responsible for each task
5. **GUI Version**: Use Qt or wxWidgets for graphical interface
6. **Database Integration**: Use SQLite instead of text files

### Advice for Others Learning C++

1. **Don't Skip the Compiler Setup**: Spend time getting your environment right. It pays off.

2. **Use STL**: Don't try to implement dynamic arrays or string manipulation manually. STL is there for a reason.

3. **Read Compiler Errors Carefully**: C++ error messages are verbose but informative. The first error is usually the real problem; subsequent ones are often cascading effects.

4. **Comment Your Code**: C++'s explicit syntax helps, but comments explaining WHY you made design decisions are invaluable.

5. **Start Small**: Build the simplest version first (e.g., just creating a project), then add features incrementally.

6. **Test Frequently**: Compile and run after every small change. Don't write 200 lines then try to compile.

---

## 10. Submission Checklist

✅ **Toolkit Document (this file)**: CAPSTONE_DOCUMENTATION.md
- Overview of C++ ✓
- Setup instructions ✓
- Working example ✓
- AI prompts used ✓
- Common errors & fixes ✓
- References ✓

✅ **Working Codebase**:
- ProjectWorkflowManager.cpp ✓
- README.md with run instructions ✓
- All code tested and functional ✓

✅ **GitHub Repository**:
- Repository created: [Your GitHub Link Here]
- Code pushed to main branch
- README visible on GitHub homepage
- All files included

✅ **Testing**:
- Compiled successfully on Windows ✓
- All menu options functional ✓
- Save/Load verified ✓
- Change requests working ✓
- Gantt chart displays correctly ✓

---

## 11. How to Push to GitHub

### Step 1: Create GitHub Account
1. Go to [github.com](https://github.com)
2. Sign up for free account
3. Verify your email

### Step 2: Install Git (if not installed)
```powershell
# Download from: https://gitforwindows.org/
# Or use winget:
winget install -e --id Git.Git
```

### Step 3: Configure Git
```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Step 4: Create Repository on GitHub
1. Click "+" icon → "New repository"
2. Name: `cpp-project-workflow-manager`
3. Description: "C++ console app for project workflow and Gantt chart management - Moringa Capstone"
4. Select "Public"
5. Check "Add README" (we'll overwrite it)
6. Click "Create repository"

### Step 5: Push Your Code
```powershell
# Navigate to your project directory
cd "C:\Users\chege\OneDrive\Desktop\C++"

# Initialize Git repository
git init

# Add all files
git add ProjectWorkflowManager.cpp README.md CAPSTONE_DOCUMENTATION.md

# Commit
git commit -m "Initial commit: Project Workflow Manager application"

# Link to GitHub (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/cpp-project-workflow-manager.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 6: Verify on GitHub
1. Go to your repository URL
2. Confirm all files are visible
3. Check README displays correctly
4. Copy repository URL for submission

---

## Conclusion

This capstone project successfully demonstrates:
- Learning a new technology (C++) using AI-assisted prompts
- Creating a functional, runnable application
- Documenting the entire learning process
- Solving real-world development team challenges

The Project Workflow & Gantt Chart Manager is ready for use by development teams, providing value in planning, tracking, and managing changes throughout the software development lifecycle.

**Repository**: [Add your GitHub link here after pushing]

**Author**: Moringa School Cohort 2025 - Capstone Project  
**Date**: December 16, 2025  
**Technology**: C++11  
**Status**: Complete ✓

---

*This documentation was created as part of the Moringa School Capstone Project, demonstrating the ability to learn and apply a new programming language through AI-assisted exploration and practical implementation.*
