# 🚀 Smart Task Manager

A premium, modern, and responsive task management application built with pure HTML5, CSS3, and Vanilla JavaScript. This application demonstrates advanced front-end development skills including CRUD operations, Local Storage persistence, glassmorphism design, and smooth animations.

![Smart Task Manager](https://img.shields.io/badge/Version-1.0.0-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

### Core Functionality
- ✅ **Create, Read, Update, Delete (CRUD)** - Full task management capabilities
- 🔍 **Live Search** - Search tasks by title, description, or category
- 🎯 **Advanced Filtering** - Filter by status, priority, or category
- 📊 **Multiple Sorting Options** - Sort by newest, oldest, priority, alphabetical, or deadline
- 💾 **Local Storage Persistence** - All tasks saved automatically, persist across sessions
- 🎨 **Dark/Light Mode** - Toggle between themes with smooth transitions

### Task Features
- 📌 **Pin Important Tasks** - Keep important tasks at the top
- ⭐ **Favorite Tasks** - Mark tasks as favorites
- 📝 **Notes Section** - Add additional notes to tasks
- 🏷️ **Categories** - Work, Study, Personal, Shopping, Fitness, College, Interview, Coding
- 🔥 **Priority Levels** - Low, Medium, High with visual indicators
- 📅 **Due Dates** - Set deadlines with overdue highlighting
- ⏰ **Deadline Countdown** - Shows days until due or overdue status

### Dashboard & Analytics
- 📈 **Statistics Cards** - Total tasks, completed, pending, high priority
- 🎯 **Circular Progress** - Visual task completion percentage
- 📅 **Mini Calendar** - Highlights days with tasks
- 📊 **Weekly Productivity Chart** - Canvas-based bar chart of completed tasks
- 🔥 **Streak Counter** - Track consecutive days of task completion
- 🎯 **Daily Goal Tracker** - Progress toward daily completion goal

### User Experience
- 🎬 **Landing Animation** - Typing effect with fade and scale animations
- 🔔 **Toast Notifications** - Slide-in notifications for all actions
- ⌨️ **Keyboard Shortcuts** - Enter to add, Escape to close modals
- 🎙️ **Voice Input** - Web Speech API for voice-to-text task creation
- 🔔 **Browser Notifications** - Reminders for due tasks
- 📱 **Fully Responsive** - Works on desktop, tablet, and mobile

### Export/Import
- 📄 **Export to PDF** - Text-based export of all tasks
- 📊 **Export to CSV** - Spreadsheet-compatible export
- 📥 **Import from JSON** - Import tasks from backup files

## 🎨 Design

### Color Theme
- **Background**: #0F172A (Dark Slate)
- **Cards**: rgba(255,255,255,.06) (Glass effect)
- **Primary**: #2563EB (Blue)
- **Success**: #22C55E (Green)
- **Warning**: #F59E0B (Amber)
- **Danger**: #EF4444 (Red)
- **Text**: White
- **Secondary Text**: #CBD5E1

### Design Elements
- 🌟 **Glassmorphism** - Modern glass-like card effects
- 🎭 **Smooth Animations** - Fade, slide, scale, and hover effects
- 📐 **Soft Shadows** - Layered shadow system
- 🔲 **Rounded Corners** - Consistent border radius
- 🎨 **Gradient Accents** - Beautiful color gradients

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required

### Installation

1. **Clone or download the repository**
   ```bash
   git clone <repository-url>
   cd Smart-Task-Manager
   ```

2. **Open the application**
   Simply open `index.html` in your web browser, or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

3. **Start using the app**
   - The landing animation will play on first load
   - Add your first task using the form
   - All data is automatically saved to Local Storage

## 📖 Usage Guide

### Adding a Task
1. Fill in the task form with:
   - **Task Title** (required)
   - **Category** (optional)
   - **Priority** (Low/Medium/High)
   - **Due Date** (optional)
   - **Description** (optional)
   - **Notes** (optional)
2. Click "Add Task" or press Enter
3. Task appears in the grid with all details

### Managing Tasks
- **Complete Task**: Click the checkmark button
- **Edit Task**: Click the edit button to open the edit modal
- **Delete Task**: Click the delete button with confirmation
- **Favorite**: Click the star icon to mark as favorite
- **Pin**: Click the pin icon to keep at the top

### Search & Filter
- **Search**: Type in the search bar to filter by title, description, or category
- **Filter**: Use the dropdown to filter by status, priority, or category
- **Sort**: Use the sort dropdown to arrange tasks by various criteria

### Keyboard Shortcuts
- **Enter**: Add task (when in title field)
- **Escape**: Close modals

### Voice Input
1. Click the "Voice" button
2. Allow microphone access when prompted
3. Speak your task title
4. The text will be automatically filled in

### Export/Import
- **Export PDF**: Click "Export PDF" to download a text file
- **Export CSV**: Click "Export CSV" to download a spreadsheet file
- **Import JSON**: Click "Import JSON" to restore from backup

## 🏗️ Project Structure

```
Smart-Task-Manager/
│
├── index.html          # Main HTML structure
├── styles.css          # All CSS styles and animations
├── script.js           # JavaScript functionality
├── README.md           # Documentation
├── manifest.json       # PWA manifest (optional)
│
├── assets/             # Asset folders
│   ├── icons/          # SVG icons (if needed)
│   ├── images/         # Images (if needed)
│   └── sounds/         # Sound effects (if needed)
│
└── screenshots/        # Project screenshots
```

## 🔧 Technical Details

### Technologies Used
- **HTML5** - Semantic markup, modern features
- **CSS3** - Flexbox, Grid, Custom Properties, Animations
- **Vanilla JavaScript** - ES6+, DOM manipulation, Local Storage

### Key JavaScript Functions
- `initializeApp()` - Application initialization
- `handleAddTask()` - Create new task
- `handleEditTask()` - Update existing task
- `deleteTask()` - Remove task with confirmation
- `renderTasks()` - Render task cards
- `applyFiltersAndSort()` - Apply search, filter, and sort
- `updateStatistics()` - Update dashboard statistics
- `updateProgress()` - Update circular progress
- `renderCalendar()` - Render mini calendar
- `renderWeeklyChart()` - Draw productivity chart
- `showToast()` - Display toast notifications
- `toggleTheme()` - Switch between dark/light mode

### Data Structure
```javascript
{
  id: "timestamp",
  title: "Task title",
  category: "work|study|personal|...",
  priority: "low|medium|high",
  dueDate: "YYYY-MM-DD",
  description: "Task description",
  notes: "Additional notes",
  status: "pending|completed",
  createdAt: "ISO timestamp",
  completedAt: "ISO timestamp|null",
  favorite: boolean,
  pinned: boolean
}
```

### Local Storage Keys
- `smartTasks` - Array of task objects
- `smartTheme` - Current theme ('light' or 'dark')
- `smartStreak` - Current streak count
- `smartLastDate` - Last completion date

## 🎯 Browser Compatibility

- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

**Note**: Voice input requires browser support for Web Speech API (Chrome/Edge/Safari).

## 🌟 Bonus Features Implemented

- ⭐ **Favorite Tasks** - Mark important tasks
- 📌 **Pin Important Tasks** - Keep at top of list
- 📊 **Weekly Productivity Chart** - Canvas-based visualization
- 📅 **Task Deadline Countdown** - Days until due display
- ⏰ **Overdue Task Highlight** - Visual warning for overdue tasks
- 🎯 **Daily Goal Tracker** - Progress toward 5-task daily goal
- 🔥 **Streak Counter** - Consecutive days with completed tasks
- 📄 **Export Tasks to PDF** - Text-based export
- 📊 **Export Tasks to CSV** - Spreadsheet export
- 📥 **Import Tasks from JSON** - Backup/restore functionality
- 🎙️ **Voice Input** - Web Speech API integration
- 🔔 **Browser Notifications** - Due task reminders
- 🎨 **Multiple Theme Colors** - Dark/Light mode toggle
- 📝 **Notes Section** - Additional task notes
- 📸 **Modern SVG Icons** - Inline SVG icons throughout

## 📱 Responsive Design

The application is fully responsive and works seamlessly on:
- 🖥️ **Desktop** (1200px+)
- 💻 **Laptop** (768px - 1199px)
- 📱 **Tablet** (481px - 767px)
- 📲 **Mobile** (≤480px)

## 🎓 Learning Outcomes

This project demonstrates proficiency in:
- ✅ Modern HTML5 semantic markup
- ✅ Advanced CSS3 (Flexbox, Grid, Animations, Custom Properties)
- ✅ Vanilla JavaScript (ES6+, DOM manipulation)
- ✅ CRUD operations
- ✅ Local Storage API
- ✅ Responsive design principles
- ✅ Glassmorphism design pattern
- ✅ Animation and transitions
- ✅ Form validation
- ✅ Search, filter, and sort algorithms
- ✅ Canvas API for charts
- ✅ Web Speech API
- ✅ Browser Notifications API
- ✅ File I/O operations
- ✅ Modular, clean code architecture

## 🤝 Contributing

This is a portfolio project. Feel free to fork and customize for your own use!

## 📄 License

This project is open source and available for educational purposes.

## 👤 Author

**Archana Vhandre**

- GitHub: [archanavhandre](https://github.com/archanavhandre)
- Made with ❤️

## 🙏 Acknowledgments

- Icons from [Feather Icons](https://feathericons.com/)
- Design inspiration from modern SaaS applications
- Glassmorphism design trend

## 📝 Future Enhancements

Potential improvements for future versions:
- [ ] Drag and drop task reordering
- [ ] Subtasks within tasks
- [ ] Task dependencies
- [ ] Team collaboration features
- [ ] Cloud sync with backend
- [ ] Mobile app (React Native)
- [ ] AI-powered task suggestions
- [ ] Pomodoro timer integration
- [ ] Calendar view with drag-drop
- [ ] Kanban board view
- [ ] Task templates

## 🎓 Placement Tips

After completing this project, consider building these additional portfolio projects:

1. **Expense Tracker** - CRUD + Charts + Local Storage
2. **Student Management System** - PHP + MySQL CRUD
3. **Employee Management Dashboard** - PHP + MySQL + Admin Panel

These projects together will create a strong portfolio for campus placements!

---

**Version**: 1.0.0  
**Last Updated**: 2026  
**Status**: Production Ready ✅
