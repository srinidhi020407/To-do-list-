# Testing Checklist & QA Report ✅

Manual functional and UI testing performed for the **Daily To-Do List App** across mobile and desktop browsers.

## 🧪 Functional Test Cases

| Test ID | Feature | Action Taken | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Add Valid Task | Typed `"Finish project"` and clicked **Add** | Task appears immediately in the list and input clears | ✅ Pass |
| **TC-02** | Empty Input Guard | Clicked **Add** with an empty input box | Nothing is added to the list | ✅ Pass |
| **TC-03** | Complete Task | Tapped on an existing task item | Text gets a strikethrough line and turns gray | ✅ Pass |
| **TC-04** | Undo Complete | Tapped a completed task a second time | Strikethrough is removed and task returns to active | ✅ Pass |
| **TC-05** | Delete Task | Clicked the `✕` button next to a task | Task is permanently removed from the list | ✅ Pass |
| **TC-06** | LocalStorage Persistence | Added tasks and refreshed the browser page | All saved tasks and completion states remain intact | ✅ Pass |

## 📱 Responsiveness & Browser Compatibility
- [x] **Mobile View (Chrome / Safari):** Card centers cleanly with comfortable touch targets.
- [x] **Desktop View (Chrome / Edge):** Centered layout with soft gradient background and hover states.
