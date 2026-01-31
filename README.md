# ScholarlyFlow 🎓

> Your academic autopilot for managing coursework and study schedules.

## Overview

ScholarlyFlow is a student-focused task manager designed to replace messy planners and scattered syllabi. It allows you to organize assignments by course and automatically prioritizes your study schedule based on upcoming deadlines. Built as a fast, offline-first Single Page Application, your data lives in your browser, keeping your schedule private and accessible instantly.

## Tech Stack

*   **Framework:** React 18
*   **Build Tool:** Vite
*   **Styling:** Tailwind CSS
*   **Icons:** Lucide React
*   **Date Management:** date-fns
*   **Persistence:** LocalStorage API (Custom Hooks)

## Key Features

*   **Course Organization:** Group tasks by subject (e.g., Math, History, CS).
*   **Smart Dashboard:** Automatically highlights what is due next.
*   **Persistent Data:** Your schedule is saved automatically to your browser.
*   **Task Tracking:** Mark assignments as complete and track your progress.
*   **Priority Sorting:** Never miss a deadline with urgency-based sorting.

## Getting Started

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/scholarly-flow.git
    cd scholarly-flow
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Start the development server**
    ```bash
    npm run dev
    ```

4.  **Open your browser**
    Navigate to `http://localhost:5173` to start organizing your semester.

## Project Structure

*   `src/components`: Reusable UI components
*   `src/context`: State management (StorageContext)
*   `src/hooks`: Custom hooks (useLocalStorage)
*   `src/utils`: Helper functions (date formatting, sorting logic)

## Documentation

*   See [TASKLIST.md](./TASKLIST.md) for the development roadmap.
*   See [LEARNINGS.md](./LEARNINGS.md) for technical insights gathered during development.
*   See [.dev0/RULES.md](./.dev0/RULES.md) for AI coding guidelines.