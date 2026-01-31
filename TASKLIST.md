# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Project Scaffolding & Setup**
  Initialize the React + Vite project. Install Tailwind CSS and date-fns. Configure the basic folder structure (components, contexts, hooks, utils). Create a basic layout shell with a responsive navigation bar.

- [ ] ⏳ **Implement Data Context & LocalStorage Hook**
  Create a `StorageContext` and a custom `useLocalStorage` hook. Define the TypeScript interfaces for `Course` (id, name, color) and `Task` (id, courseId, title, dueDate, isCompleted). Implement functions to load data on mount and save data on change.

## Phase 2

- [ ] ⏳ **Course Management Features**
  Build the 'Manage Courses' view. Users should be able to add a new course (with a name and color picker), edit existing courses, and delete them. Deleting a course should warn about cascading task deletion.

- [ ] ⏳ **Task Creation Interface**
  Create a reusable 'Add Task' modal or form. It must include fields for Title, Description, Due Date, and a dropdown to select the linked Course. Ensure validation requires a Course to be selected.

- [ ] ⏳ **Task List & Filtering**
  Develop the main 'All Tasks' view. Display tasks in a list, grouped by date or course. Implement functionality to toggle 'isCompleted' status. Add basic filtering (e.g., Show All vs. Incomplete Only).

## Phase 3

- [ ] ⏳ **Smart Schedule Logic**
  Implement the sorting logic for the Dashboard. Create a utility function that scores tasks based on days remaining until due date. Tasks due sooner appear first. Overdue tasks should be flagged urgently.

- [ ] ⏳ **Dashboard 'Up Next' View**
  Build the Home Dashboard. It should display the top 3-5 tasks from the Smart Schedule logic defined in the previous task. Include a 'Quick Add' button for rapid task entry.

## Phase 4

- [ ] ⏳ **UI Polish & Empty States**
  Add empty states (e.g., 'No assignments due! Relax.') when lists are empty. Improve visual feedback on task completion (strikethrough animation). Ensure mobile responsiveness for the course list and task cards.

## Phase 5

- [ ] ⏳ **Documentation & Launch Prep**
  Finalize code comments. Verify that the README is up to date. Ensure the application handles a 'fresh start' (empty local storage) gracefully without errors.

---

_Last updated by dev0 automation_
