# Synapse 🚀


> A high-performance, open-source file explorer bridging the gap between macOS elegance and Windows power.

Synapse is a next-generation, cross-platform file manager designed for developers, creators, and power users. It eliminates the friction of switching between operating systems by combining the highly intuitive visual navigation of macOS Finder with the deep, robust system control of Windows File Explorer.

---

## ✨ Features

* **Miller Column Navigation:** Visually traverse deep, complex directory trees at a single glance.
* **Editable Breadcrumb Paths:** Instantly click into the address bar to copy system paths or paste a path to jump directly to a folder.
* **Unified Quick Look:** Press the Spacebar to instantly preview code files, PDFs, images, and videos.
* **Advanced Context Menus:** A clean, customizable right-click menu that retains granular control without OS-level clutter.
* **Color Tags:** Visually categorize files across different drives and directories.

---

## 🏗️ Architecture

Synapse uses a decoupled, hybrid architecture to ensure maximum performance even when reading directories with thousands of files.



* **The UI Layer (Electron & React):** Delivers a fluid, customizable interface that never blocks the main thread during heavy I/O operations.
* **The Engine (Python & FastAPI):** A lightning-fast local REST API that handles all raw file-system operations (scanning, indexing, executing) using optimized libraries.

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed on your machine:
* Node.js (v18 or higher)
* Python (3.9 or higher)
* Git

---
