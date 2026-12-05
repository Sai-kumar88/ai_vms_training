# VAPS Academy — Learning Portal

A lightweight, responsive static web portal for VAPS Academy featuring AI training courses and interactive VMS walkthroughs powered by Arcade in a single unified dashboard.

## Features

- **Unified Course Dashboard**: Clean, responsive grid displaying all AI training and VMS courses with category filters (`All Courses`, `AI Training`, `VMS Walkthroughs`).
- **Course Overview Pages**: In-portal outlines for *Claude 101* and *AI Fluency: Framework and Foundations* (including the 4D Framework) alongside direct launch links.
- **Interactive Walkthroughs**: Embedded [Arcade](https://demo.arcade.software) step-by-step VMS guides with responsive sizing and popout support.
- **Zero Build Setup**: Pure HTML, CSS, and vanilla JavaScript in a single `index.html` file.

## Included Courses

### AI Training
1. **Claude 101**
   - An introduction to Claude and its practical applications for everyday work and learning.
2. **AI Fluency: Framework and Foundations**
   - Explore the foundations of AI fluency and the 4D framework (Delegation, Description, Discernment, Diligence) for working effectively with AI.

### VMS Interactive Walkthroughs
3. **Record Minutes of a Meeting and Add Participants**
   - Learn how to record meeting minutes, manage agendas, capture AI transcripts, and add participants in VMS.
4. **Create and Assign a New Task or Issue**
   - Explore how to navigate Issue Manager, categorize tasks, assign team members, and track resolution in VMS.

## Project Structure

```text
ai_vms_training/
├── index.html   # Complete VAPS Academy Learning Portal (HTML, CSS, JS)
└── README.md    # Project documentation and run instructions
```

## How to Run

> **Note:** An active internet connection is required to load the `Inter` Google Font and the embedded Arcade interactive walkthroughs.

### Option 1: Run with a Local Web Server (Recommended)

Serving the file over `http://127.0.0.1` avoids `file://` origin restrictions for embedded iframes. Note that starting a local server only listens in the terminal—you still need to open the URL in your browser.

**Using Python 3 (from inside `ai_vms_training/`):**
```powershell
cd ai_vms_training
python -m http.server 8000 --bind 127.0.0.1
```
Or from the parent folder (`ai training vms/`):
```powershell
python -m http.server 8000 --bind 127.0.0.1 --directory ai_vms_training
```
Then open **`http://127.0.0.1:8000`** (or **`http://localhost:8000`**) in your browser.

> **Tip:** Avoid clicking `http://[::]:8000/` if Python binds to IPv6 wildcard (`::`); use `--bind 127.0.0.1` or open `http://localhost:8000` directly.

**Using Node.js (from inside `ai_vms_training/`):**
```powershell
cd ai_vms_training
npx serve .
```
Then open the local URL printed in the terminal (typically `http://localhost:3000`).

**Using VS Code:**
1. Install the **Live Server** extension.
2. Right-click `index.html` and select **Open with Live Server**.

### Option 2: Open Directly in Browser

Double-click `index.html` or open it from your browser (`Ctrl+O` / `Cmd+O`).

## Adding or Updating Courses

Courses are configured in the `ARCADE_COURSES` object inside the `<script>` tag in `index.html`:

```javascript
const ARCADE_COURSES = {
  mom: {
    title: "Record Minutes of a Meeting and Add Participants",
    src: "https://demo.arcade.software/..."
  },
  task: {
    title: "Create and Assign a New Task or Issue",
    src: "https://demo.arcade.software/..."
  }
};
```

To add a new course:
1. Add a new entry to `ARCADE_COURSES` with a unique key, `title`, and Arcade embed `src` URL.
2. Add a matching `.course-card-box` element inside `.portal-courses-grid` calling `openCourse('<your-key>')`.
