# Kanban Board 
A production-ready Kanban board application demonstrating optimistic UI updates, robust state management, and automatic rollback on failures.

## Features

- **Mock Authentication**: Simple login with localStorage persistence
- **Three-Column Board**: To Do, In Progress, Done
- **Drag & Drop**: Intuitive task movement between columns
- **Optimistic UI**: Instant feedback on all user actions
- **Automatic Rollback**: Failed operations revert state automatically
- **Toast Notifications**: Clear error feedback to users
- **Responsive Design**: Works seamlessly on all screen sizes
- **TypeScript**: Full type safety throughout the application


### Overview

This application implements a comprehensive optimistic UI strategy where all user actions (adding tasks, moving tasks, deleting tasks) update the UI immediately before any API response. If the API call fails, the UI automatically rolls back to its previous state.

### Implementation Details

#### 1. State Management Architecture

The application uses React Context API with three main contexts:

- **AuthContext**: Manages user authentication state with localStorage persistence
- **BoardContext**: Handles all board state and optimistic updates
- **ToastContext**: Manages error notifications
