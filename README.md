# EchoHub

EchoHub is a comprehensive collaborative workspace platform built with a React frontend and a Node.js/Express backend. It integrates multiple productivity tools and real-time collaboration features into a single, unified interface.

## Key Features

- **Real-Time Collaboration**: Dynamic chat and workspace updates powered by Socket.io.
- **Git & GitHub Integration**: Directly view commits, branches, issues, pull requests, and browse the codebase within your workspace.
- **Notion Integration**: Dynamically create and manage Notion pages from EchoHub.
- **Google Meet Integration**: Create meetings, view meeting histories, and automatically generate meeting notes/captions.
- **Smart Onboarding**: Personalized onboarding journeys and task suggestions for workspace members.
- **AI Coding Bot & Assistant**: A floating AI chatbot powered by Google Gemini to assist users in their work.
- **Architecture Diagrams**: Automatically generate and visualize codebase architecture diagrams.
- **Semantic Search**: Powered by Vector Search to find documents, files, and resources in your workspace efficiently.

## Project Structure

```
Technovista/
├── client/          # Vite + React frontend application
│   ├── src/
│   │   ├── components/    # Interactive components (Chat, Timeline, Integrations)
│   │   ├── context/       # Auth and Socket contexts
│   │   └── App.jsx
│   └── package.json
└── server/          # Node.js + Express backend application
    ├── routes/      # API routing (auth, github, meet, notion, tasks)
    ├── models/      # Mongoose schemas (users, workspaces, chat, meetings)
    ├── services/    # Core business logic (AI, email, search)
    └── server.js
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- MongoDB
- GitHub Developer App credentials (optional, for integrations)
- Notion API credentials (optional, for integrations)
- Google OAuth credentials (optional, for Google Meet integrations)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Manikanta6205/EchoHub.git
   cd EchoHub
   ```

2. Set up the client:
   ```bash
   cd client
   npm install
   ```

3. Set up the server:
   ```bash
   cd ../server
   npm install
   ```

### Running the Project

- **Start backend server (dev mode)**:
  ```bash
  cd server
  npm run dev
  ```
- **Start frontend client**:
  ```bash
  cd client
  npm run dev
  ```
