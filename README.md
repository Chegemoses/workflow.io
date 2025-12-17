# Project Workflow & Gantt Chart Manager

A beautiful, interactive web application that helps development teams manage project workflows, generate visual Gantt charts, and track change requests during the development lifecycle.

## 🎯 Features

- **Visual Project Creation**: Initialize projects as "Documentation" or "System Development"
- **Automatic Workflow Generation**: Creates phase-based task breakdowns based on project type
- **Interactive Gantt Chart**: Beautiful visual timeline with color-coded task status
- **Change Request Tracking**: Log and manage stakeholder-requested changes with priority levels
- **Task Status Management**: Update task progress with instant visual feedback
- **Data Persistence**: Save and load projects as JSON files
- **Responsive Design**: Works on desktop and mobile devices
- **Modern UI**: Gradient backgrounds, smooth animations, and intuitive interface

## 📋 System Requirements

- **Operating System**: Windows, Linux, or macOS
- **Web Browser**: 
  - Chrome 90+ (Recommended)
  - Firefox 88+
  - Edge 90+
  - Safari 14+
- **No Installation Required**: Runs directly in your browser!
- **Internet**: Not required (works offline)

## 🛠️ Installation & Setup

### Method 1: Double-Click (Easiest)

1. **Download the files** to your computer
2. **Find `index.html`** in your file explorer
3. **Double-click `index.html`** - it will open in your default web browser
4. **Start using the app!** No installation needed

### Method 2: Using VS Code Live Server (Recommended for Development)

1. **Open VS Code**
2. **Install "Live Server" extension** (if not already installed)
3. **Open the project folder** in VS Code
4. **Right-click on `index.html`** and select "Open with Live Server"
5. **The app will open** in your browser at `http://127.0.0.1:5500`

### Method 3: PowerShell/Terminal

1. **Navigate to the project folder**:
   ```powershell
   cd "C:\Users\chege\OneDrive\Desktop\C++"
   ```

2. **Open in browser**:
   ```powershell
   # Windows PowerShell
   Start-Process index.html
   
   # Or specify browser
   Start-Process chrome index.html
   ```

### Method 4: Host on GitHub Pages (Share with Team)

1. **Push your code to GitHub**
2. **Go to Settings > Pages**
3. **Select main branch as source**
4. **Your app will be live at**: `https://yourusername.github.io/repo-name/`

## 📖 How to Use

### 1. Create a New Project

1. **Fill in the form** on the left sidebar:
   - **Project Name**: e.g., "E-Commerce Website"
   - **Project Type**: Select "System Development" or "Documentation"
   - **Duration**: Enter number of weeks (e.g., 12)

2. **Click "🚀 Create Project"**

The application will automatically generate appropriate phases:
- **System Development**: Requirements Analysis → System Design → Implementation → Testing → Deployment
- **Documentation**: Requirements Gathering → Research & Analysis → Draft Writing → Review & Revisions → Finalization

### 2. View Gantt Chart

The **Gantt Chart tab** displays:
- Visual timeline with colored bars for each task
- Task names, durations, and current status
- Color coding:
  - 🟦 **Blue** = In Progress
  - 🟩 **Green** = Completed
  - ⬜ **Gray** = Not Started
- Hover over bars for details
- Week numbers across the top

### 3. Add Change Request

1. **Click "📝 Add Change Request"** in the sidebar
2. **Fill in the modal**:
   - Select affected task from dropdown
   - Describe the change needed
   - Set target week for implementation
   - Choose priority (Low/Medium/High)
3. **Click "Add Change Request"**
4. **View in the "Change Requests" tab**:
   - Color-coded priority badges
   - Affected task and target week
   - Status tracking (Pending/In Progress/Resolved)

### 4. Update Task Status

1. **Click "✏️ Update Task Status"** in the sidebar
2. **Select a task** from the dropdown
3. **Choose new status**:
   - Not Started
   - In Progress
   - Completed
4. **Click "Update Status"**
5. **See instant visual update** in the Gantt chart with color changes

### 5. View Project Overview

1. **Click "ℹ️ Project Overview" tab**
2. **See comprehensive stats**:
   - Project information
   - Completion percentage
   - Task summary (Completed/In Progress/Not Started)
   - Detailed task list with status colors

### 6. Save Project

1. **Click "💾 Save Project"**
2. **A JSON file downloads** automatically
3. **Save it** to your desired location
4. **File name format**: `ProjectName_project.json`

### 7. Load Project

1. **Click "📂 Load Project"**
2. **Select your saved JSON file**
3. **Project loads instantly** with all data restored
4. **Continue working** where you left off

## 📁 File Structure

```
C++/
├── index.html                     # Main application (HTML + CSS + JavaScript)
├── README.md                      # This file - How to run the app
├── CAPSTONE_DOCUMENTATION.md      # Capstone project documentation
└── *_project.json                 # Saved project files (generated when you save)
```

## 🐛 Common Issues & Solutions

### Issue 1: Page Not Loading or Blank Screen
**Solution**: 
- Ensure you're opening `index.html` directly, not trying to open it as text
- Right-click → Open with → Choose your browser
- Clear browser cache (Ctrl+Shift+Delete)
- Try a different browser

### Issue 2: Buttons Not Working
**Solution**: 
- Make sure JavaScript is enabled in your browser
- Check browser console (F12) for any errors
- Refresh the page (Ctrl+R or F5)

### Issue 3: Gantt Chart Not Displaying Correctly
**Solution**: 
- Ensure you've created a project first by filling the form
- Try refreshing the page
- Check that you entered a valid number for weeks (4-52)

### Issue 4: Can't Save Project
**Solution**: 
- Check browser download settings - may be blocking downloads
- Ensure pop-ups are allowed for the page
- Try a different browser

### Issue 5: Loaded Project Shows Wrong Data
**Solution**: 
- Verify you're loading the correct JSON file
- Ensure the file wasn't manually edited (corrupted format)
- Create a new project and save again

## 🎓 Use Cases

1. **Project Managers**: Create visual timelines for project planning
2. **Development Teams**: Track task progress and identify bottlenecks
3. **Stakeholders**: Request and track changes during testing phases
4. **Documentation Teams**: Plan and manage documentation workflows
5. **Students**: Learn project management basics with hands-on tool
**Open `index.html`** in your browser
2. **Create a 12-week "Mobile App" system development project**
3. **View the beautiful Gantt chart** with color-coded task bars
4. **Update first task** to "In Progress" - watch it turn blue
5. **Add a change request**: "Integrate biometric authentication" on week 8
6. **Switch to Change Requests tab** to see priority-coded cards
7. **Mark second task as "Completed"** - see it turn green
8. **View Project Overview** for completion statistics
9. **Save the project** - downloads as JSON file
10. **Load it later** to continue work

## 🔗 Additional Resources

- [HTML5 Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS3 Guide](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [JavaScript Tutorial](https://developer.mozilla.org/en-US/docs/Web/JavaScript
- [C++ Documentation](https://en.cppreference.com/)
- [MinGW-w64 Download](https://www.mingw-w64.org/)
- [GCC Manual](https://gcc.gnu.org/onlinedocs/)
- [Project Management Basics](https://www.pmi.org/)

## 📄 License

This project is for educational purposes as part of the Moringa School capstone project.

## 👨‍💻 Author

## 🎨 Features Showcase

- **Modern UI/UX**: Beautiful gradients, smooth animations, rounded corners
- **Color-Coded Status**: Instantly see task progress with intuitive colors
- **Responsive Design**: Works on desktop, tablet, and mobile
- **No Dependencies**: Pure HTML/CSS/JavaScript - no frameworks needed
- **Offline Ready**: Works without internet connection
- **Fast & Lightweight**: Loads instantly, no server required

## 🚀 Deployment Options

### Option 1: GitHub Pages (Free Hosting)
1. Push code to GitHub
2. Enable Pages in repository settings
3. Share the live URL with your team

### Option 2: Local Network Sharing
1. Use Python: `python -m http.server 8000`
2. Share your IP: `http://your-ip:8000`
3. Team can access on same network

### Option 3: File Sharing
1. Zip the `index.html` file
2. Send to team members
3. They double-click to use

---

**Note**: This is a single-page web application. All code is contained in `index.html` for easy portability and sharing

**Note**: This is a console-based application. For best experience, use a terminal with UTF-8 encoding support to properly display the Gantt chart visualization characters.
