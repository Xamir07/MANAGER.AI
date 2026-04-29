​A modern, full-stack task management application that leverages Claude AI to help users cut through the noise. Beyond simple CRUD functionality, this app analyzes your workload to provide smart summaries and intelligent priority suggestions.
​✨ Features
​Smart Prioritization: Uses Claude AI to analyze task deadlines and descriptions to suggest what you should tackle first.
​Task Summarization: Get a high-level overview of your "State of the Union" across all active projects.
​Full CRUD: Create, Read, Update, and Delete tasks with ease.
​Persistent Storage: Robust data management using PostgreSQL and TypeORM.
​Responsive UI: Built with React and Tailwind CSS for a seamless experience across devices.
​🛠️ Tech Stack
​Frontend
​React.js: Functional components and Hooks (useState, useEffect).
​Tailwind CSS: Utility-first styling for a clean, modern look.
​Axios: For streamlined API communication.
​Backend
​Node.js & Express: Fast, unopinionated web framework.
​TypeORM: Data mapper for interacting with PostgreSQL using TypeScript/JavaScript entities.
​PostgreSQL: Reliable relational database for task persistence.
​AI Integration
​Anthropic SDK: Powering the "Smart Assistant" features via Claude.
​🏗️ Project Structure
├── client/           # React frontend
├── server/           # Node.js + Express backend
│   ├── src/
│   │   ├── entities/ # TypeORM Database Models
│   │   ├── routes/   # API Endpoints
│   │   └── index.ts  # Server entry point
└── README.md
🚦 Getting Started
​Prerequisites
​Node.js (v18+)
​PostgreSQL installed and running
​An Anthropic API Key
​1. Backend Setup
   Navigate to /server.
   Install dependencies: npm install.
   Create a .env file and add your credentials.
PORT=5000
DATABASE_URL=postgres://user:password@localhost:5432/task_db
ANTHROPIC_API_KEY=your_key_here
   Start the server: npm run dev.
2. Frontend Setup
​  Navigate to /client.
​  Install dependencies: npm install.
​  Start the development server: npm start.
​🤖 AI Logic Overview
​The core "AI Magic" happens in the /ai/summarise endpoint. The backend compiles the user's current task list into a structured prompt:
​"Here are my tasks: [Task List]. Based on the due dates and the nature of the descriptions, suggest which 3 tasks I should prioritize today and provide a 2-sentence summary of my current workload."
​📝 Future Roadmap
​[ ] User Authentication (JWT).
​[ ] Category-based task filtering.
​[ ] Drag-and-drop Kanban board view.
​[ ] Voice-to-task creation using Whisper API.
