# 👻 Gitergeist v2.0 — Desktop Git Automation Tool

A standalone desktop application built with **Python**, **Flask**, **PyWebView**, and **PyAutoGUI** that automates routine local Git workflows (`add`, `commit`, and `push`) through a clean graphical interface.

## 📋 Overview

Gitergeist wraps a local Flask web server inside a native desktop window using `pywebview` and packages all assets into a standalone executable via **PyInstaller** (`sys._MEIPASS` runtime path resolution).

### How It Works
1. **Native Desktop UI:** Launches a dedicated desktop window (`1000x700`) powered by Flask and PyWebView.
2. **Automated Git Workflow:** Receives the target local repository path via form submission, opens the Windows Command Prompt, navigates to the directory, and executes `git add .`, `git commit -m "Commit do dia DD/MM/YYYY"`, and `git push`.
3. **Standalone Packaging:** Configured with `Gitergeist.spec` to bundle `templates/` and `static/` folders into a single distributable build.

## 📂 Project Structure

```text
gitergeist-git-automation/
├── static/              # CSS, JS, and frontend assets
├── templates/           # Jinja2 HTML interface
├── app.py               # Flask server, PyAutoGUI automation, and PyWebView entry point
├── Gitergeist.spec      # PyInstaller build specification
├── icone.ico            # Windows desktop application icon
└── requirements.txt     # Project dependencies
