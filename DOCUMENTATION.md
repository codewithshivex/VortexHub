# VortexCode Documentation

## Architecture
VortexCode is built as an Electron-based desktop application using React for the frontend and Vite for the build process. It utilizes a modular architecture to handle distinct features like meetings, project management, and AI assistance.

## Technology Stack
- **Frontend**: React, TypeScript, Tailwind CSS
- **Desktop Environment**: Electron
- **Build Tool**: Vite
- **Web4 Integration**: Blockchain-ready components and AI agent interfaces.
- **Communication**: Jitsi Meet for embedded video calls.

## Component Overview

### 1. AI Assistant
The AI assistant is integrated throughout the application to provide real-time code suggestions, documentation search, and project insights.

### 2. Jitsi Integration
Located in the `Audit` and `Meetings` modules, Jitsi allows users to start or join meetings without leaving the IDE.

### 3. Kanban Board
A feature-rich Kanban board for managing tasks, tracking progress, and assigning items to team members.

### 4. Database Layer
The `electron/database.ts` handles local data persistence for projects, settings, and logs.

---
## Project Structure
- `src/`: Main React application logic.
- `electron/`: Main process and preload scripts for the desktop app.
- `public/`: Static assets.
- `heavenly_ranker/`: Submission root directory.
