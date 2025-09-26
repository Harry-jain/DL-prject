# Queue Factor Visualizer

An interactive educational tool that visualizes how computational tasks are queued, scheduled, and processed by CPUs and GPUs. This project aims to make complex machine learning and computer architecture concepts accessible and intuitive through real-time simulation.

## ✨ Key Features

- **Interactive Simulation**: Dynamically add tasks and watch them move through the queue to the processing units.
- **CPU vs. GPU Comparison**: Instantly switch between CPU (few, powerful cores) and GPU (many, parallel cores) models to see the performance impact.
- **Scheduling Algorithms**: Experiment with different scheduling algorithms (FIFO, LIFO, SJF) and observe how they affect task execution order and efficiency.
- **Real-Time Metrics**: Monitor key performance indicators like unit utilization, average task wait time, and average processing time.
- **Granular Core Inspection**: Click on individual cores to see their current status, the specific task they are processing, and timing details.
- **Educational Content**: Includes an introduction to core concepts and a final assessment to test your knowledge.
- **Responsive Design**: Optimized for desktop viewing to provide a comprehensive dashboard experience.

## 💻 Tech Stack

- **Frontend**:
  - [React](https://react.dev/)
  - [TypeScript](https://www.typescriptlang.org/)
  - [Tailwind CSS](https://tailwindcss.com/)
  - **Babel Standalone** (for in-browser transpilation)

## 🚀 Getting Started

This project has been configured to run directly in the browser without any build steps or package installations (like `npm install`).

All you need is a modern web browser and a simple local web server.

### Why a Local Server?

Modern browsers have security restrictions that prevent JavaScript modules from loading correctly when you open an `index.html` file directly from your computer (`file:///...`). Using a local server is **required** to make the interactive parts of this application work.

### Easiest Method: VS Code + Live Server

1.  **Download the Code**: Download and unzip all the project files to a folder on your laptop.

2.  **Open in VS Code**: Open the project folder in Visual Studio Code (a free code editor).

3.  **Install Live Server Extension**: If you don't have it, go to the Extensions view (`Ctrl+Shift+X`), search for `Live Server` by Ritwick Dey, and install it.

4.  **Run the App**: Right-click the `index.html` file in the VS Code file explorer and choose **"Open with Live Server"**.

Your browser will open, and the application will be running. That's it!

## 📁 Project Structure

```
/
├── components/          # Contains all React components
│   ├── Assessment.tsx
│   ├── CompletedTasksVisualizer.tsx
│   ├── Controls.tsx
│   ├── Icons.tsx
│   ├── Introduction.tsx
│   ├── MobileBlocker.tsx
│   ├── ProcessingUnitsVisualizer.tsx
│   ├── StatsDisplay.tsx
│   └── TaskQueueVisualizer.tsx
│
├── hooks/               # Custom React hooks
│   └── useQueueSimulation.ts # The core logic for the simulation
│
├── types.ts             # Global TypeScript type definitions
├── App.tsx              # Main application component and router
├── index.html           # The single HTML entry point for the app
├── index.tsx            # The root React rendering script
├── metadata.json        # Application metadata
└── README.md            # This file
```

---

## 🔗 Backend Integration Guide

This frontend is fully functional on its own, but you can enhance it by connecting it to a backend. A backend can store user data, serve dynamic content, or even run more complex simulations.

### 1. Why Add a Backend?

- **Dynamic Content**: Load assessment questions from a database instead of hardcoding them.
- **User Accounts & Progress**: Allow users to sign up, save their assessment scores, and track their learning progress.
- **Persistent Simulations**: Save a user's simulation state and configuration to be restored later.
- **Leaderboards**: Create a leaderboard for assessment scores.

### 2. Designing the API

Let's assume you're building a REST API with Node.js/Express, Python/Flask, or a similar framework. Here are some example endpoints you might create:

| Method | Endpoint                | Description                                        |
| :----- | :---------------------- | :------------------------------------------------- |
| `GET`  | `/api/assessment`       | Fetches the list of assessment questions and answers. |
| `POST` | `/api/assessment/submit`| Submits a user's score to be saved.                |
| `GET`  | `/api/user/progress`    | Retrieves the current user's progress.             |
| `POST` | `/api/simulation/save`  | Saves the state of a user's simulation.            |

### 3. Connecting the Frontend to the Backend

#### Step A: Set up Environment Variables

To avoid hardcoding your backend URL, use environment variables. Since we don't have a build system, we can create a simple configuration file.

1.  Create `config.ts` in the root directory:
    ```typescript
    // config.ts
    const API_BASE_URL = 'http://localhost:8000/api'; // Your backend server URL

    export default API_BASE_URL;
    ```

#### Step B: Refactor a Component to Fetch Data

Let's refactor `components/Assessment.tsx` to fetch questions from the backend instead of using the hardcoded array.

**Current `Assessment.tsx` (simplified):**
```tsx
import React, { useState } from 'react';

// Hardcoded questions array
const questions: Question[] = [
  {
    question: "Which processing unit is best...",
    // ...
  },
];

const Assessment: React.FC = () => {
  // ... component logic uses the hardcoded 'questions' array
  return (
    // JSX
  );
};
```

**New `Assessment.tsx` fetching data:**
```tsx
import React, { useState, useEffect } from 'react';
import { CheckCircleIcon, XCircleIcon } from './Icons.tsx';
import API_BASE_URL from '../config.ts'; // Import the base URL

interface Question {
  question: string;
  options: string[];
  correctAnswerIndex: number;
  explanation: string;
}

const Assessment: React.FC = () => {
  const [questions, setQuestions] = useState<Question[]>([]);
  const [currentQuestionIndex, setCurrentQuestionIndex] = useState(0);
  // ... other state variables: selectedAnswer, showFeedback, score, etc.
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  // Fetch questions from the backend when the component mounts
  useEffect(() => {
    const fetchQuestions = async () => {
      try {
        setIsLoading(true);
        // NOTE: You'll need to add your config.ts file and import it
        const response = await fetch(`${API_BASE_URL}/assessment`);
        if (!response.ok) {
          throw new Error('Failed to fetch questions from the server.');
        }
        const data = await response.json();
        setQuestions(data);
        setError(null);
      } catch (err: any) {
        setError(err.message);
        console.error(err);
      } finally {
        setIsLoading(false);
      }
    };

    fetchQuestions();
  }, []); // Empty dependency array means this runs once on mount

  // ... (rest of the component logic)
  
  if (isLoading) {
    return <div className="text-center p-8">Loading Assessment...</div>;
  }
  
  // ... (rest of the JSX)
};

export default Assessment;
```

#### Step C: Handle CORS on the Backend

When your frontend (e.g., `http://localhost:5500`) tries to request data from your backend (e.g., `http://localhost:8000`), the browser will block it. You must enable **CORS (Cross-Origin Resource Sharing)** on your backend server.

**Example for a Node.js/Express backend:**
```bash
# Install the cors middleware
npm install cors
```
```javascript
// In your main server file (e.g., index.js)
const express = require('express');
const cors = require('cors');
const app = express();

// Configure CORS
const corsOptions = {
  origin: 'http://127.0.0.1:5500', // The origin of your Live Server
  optionsSuccessStatus: 200
};
app.use(cors(corsOptions));

// Define your API routes
app.get('/api/assessment', (req, res) => {
  const questions = [
      // Your questions data from a database
  ];
  res.json(questions);
});

const PORT = 8000;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

## 🤝 Contributing

Contributions are welcome! If you have ideas for new features, improvements, or bug fixes, please follow these steps:

1.  **Fork** the repository.
2.  Create a new branch (`git checkout -b feature/your-feature-name`).
3.  Make your changes.
4.  **Commit** your changes (`git commit -m 'Add some amazing feature'`).
5.  **Push** to the branch (`git push origin feature/your-feature-name`).
6.  Open a **Pull Request**.

## 🙏 Acknowledgements

- Made by Harsh Jain (B54) and team.