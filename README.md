# English Reading Practice App

A modern, offline-first web application designed to help language learners practice reading English. Read short passages one sentence at a time, click/tap any word to instantly learn its meaning, and track your vocabulary progress.

![English Reading Practice Interface](https://raw.githubusercontent.com/username/repository-name/main/screenshot.png) *(Note: Replace with a screenshot once hosted)*

## 🌟 Features

- **Progressive Difficulty Levels**: Quick access to Beginner, Intermediate, and Advanced built-in passages.
- **Document Uploader**: Upload your own `.txt`, `.md`, `.pdf`, `.docx`, or `.doc` documents. 
- **Offline Parsing**: Works entirely client-side. Word and PDF extraction occurs right in your browser, keeping your data private and offline-friendly.
- **Saved Book Library**: Remembers your uploaded books and reading progress using the browser's IndexedDB storage. Resume exactly where you left off.
- **Auto-Scroll & Reading Highlight**: Highlight active words and sentences with smooth scrolling as you read.
- **Adjustable Reading Speed**: Control the pacing via a words-per-minute (WPM) slider.
- **Interactive Dictionary**:
  - Click/tap any word in an active sentence to view its definition, part of speech, usage examples, and simplified explanation.
  - **Claude API Integration**: Optional Claude API integration for advanced context-aware AI definitions.
  - **Offline Fallback**: Uses a built-in offline learner dictionary if no API key is provided.
- **Learned Words Tracker**: A dynamic vocabulary list that automatically logs words you've looked up.
- **Premium Responsive Design**: Modern glassmorphism UI styled with a warm, readable color palette (warm paper backdrop, primary green forest themes, and clean fonts).

## ⌨️ Keyboard Shortcuts

We've integrated handy keyboard shortcuts to control the reading player without using the mouse:
- **`Enter`**: Play / start highlighting (when paused).
- **`Space`**: Pause highlighting (when playing).
- *Note: Shortcuts are intelligently disabled while typing in text inputs or textareas.*

## 🚀 Running the Project Locally

The app is built entirely using standard HTML5, CSS3, and JavaScript, meaning it has no external build steps or server-side dependencies.

To run it locally:
1. Open a terminal in the project directory.
2. Start a simple local server (to allow module loads and IndexedDB/file parsing to function correctly):
   ```bash
   python -m http.server
   ```
3. Open your browser and navigate to `http://localhost:8000`.

## 📦 Pushing to GitHub

To push this project to your GitHub account, follow these steps:

1. **Initialize Git**:
   ```bash
   git init
   ```

2. **Stage and Commit**:
   ```bash
   git add .
   git commit -m "Initial commit: English Reading Practice App with shortcuts"
   ```

3. **Rename the Default Branch**:
   ```bash
   git branch -M main
   ```

4. **Add Remote URL**:
   Create a new blank repository on GitHub, then link it using:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   ```

5. **Push to GitHub**:
   ```bash
   git push -u origin main
   ```

## 🛠️ Built With

- **HTML5 & CSS3** (Vanilla UI)
- **JavaScript** (ES6+)
- **FontAwesome** (Icon set)
- **pdf.js** (In-browser PDF parsing)
- **IndexedDB** (Browser storage for persistent book management)
