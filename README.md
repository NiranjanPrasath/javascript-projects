# javascript-projects
This repository contains all my JavaScript assignments and projects completed during my course.

## Contents
- Basic JavaScript exercises
- DOM manipulation projects
- Interactive web components
- Course assignments and challenges

## Purpose
This repository is created to track my progress, improve my coding skills, and build a strong foundation in JavaScript.

More projects will be added throughout the course.

## Tech Stack

| Category       | Technology                                                                 |
|----------------|---------------------------------------------------------------------------|
| Language       | JavaScript (ES6+)                                                         |
| Markup         | HTML5                                                                     |
| Styling        | CSS3                                                                      |
| Runtime        | Web Browser (Chrome, Firefox, Edge, Safari)                               |
| Version Control| Git & GitHub                                                              |
| Editor         | Any code editor (VS Code recommended)                                     |

> **Note:** The projects in this repository are built with **vanilla JavaScript** — no external frameworks or build tools are required. As the repository grows, additional libraries or tools may be introduced and will be listed here.

## How to Run Locally

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari)
- [Git](https://git-scm.com/downloads) installed on your machine
- (Optional) A code editor such as [VS Code](https://code.visualstudio.com/) for viewing and editing code

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/NiranjanPrasath/javascript-projects.git
   ```

2. **Navigate into the project folder**

   ```bash
   cd javascript-projects
   ```

### Running a Project

Since the projects use plain HTML, CSS, and JavaScript, no build step or dependency installation is needed. Simply open the relevant HTML file in your browser:

- **Option 1 — Double-click:** Navigate to a project folder and double-click the `index.html` (or equivalent `.html`) file to open it in your default browser.

- **Option 2 — Terminal:**

  ```bash
  # Example: open a project's HTML file directly (macOS)
  open project-folder/index.html

  # On Linux
  xdg-open project-folder/index.html

  # On Windows
  start project-folder/index.html
  ```

- **Option 3 — Live Server (recommended for development):**

  If you have VS Code, install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension, then right-click the HTML file and select **"Open with Live Server"**. This gives you auto-reload on file changes.

  Alternatively, use any static file server:

  ```bash
  # Using Node.js (npx, no install required)
  npx serve .

  # Using Python
  python3 -m http.server 8000
  ```

  Then open `http://localhost:8000` (or the port shown) in your browser.
