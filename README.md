# GenAi-Capstone-Project
## This repo will contain all the code we wrote for the GenAI capstone project.

# GenAi-Capstone-Project

This repository contains all the code developed for the GenAI Capstone Project.

## Execution Steps

Follow the steps below to run the GenAI Capstone Project locally.

### 1. Start the Backend (Port 8000)

Open a terminal and navigate to the backend directory:

```powershell
cd backend
```

Create and activate a Python virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Install the required dependencies from `requirements.txt`:

```powershell
pip install -r requirements.txt
```

Ensure that `backend/.env` contains a valid `GROQ_API_KEY`. The API key is already configured in the `.env` file.

Start the FastAPI server:

```powershell
uvicorn main:app --reload
```

The backend server will be available at:

- **API Base URL:** http://127.0.0.1:8000
- **Interactive API Documentation:** http://127.0.0.1:8000/docs

### 2. Start the Frontend (Vite Dev Server)

Open a second terminal and navigate to the frontend directory:

```powershell
cd frontend
```

Install the required Node.js dependencies from `package.json`:

```powershell
npm install
```

Start the Vite development server:

```powershell
npm run dev
```

The Vite configuration (`vite.config.ts`) is set up to proxy `/api` requests to the backend running at `http://127.0.0.1:8000`.

Once the development server starts, open the local URL displayed in the terminal (typically http://localhost:5173) in your browser.

### 3. Access the Application

Ensure that both the backend and frontend servers are running simultaneously.

You can now access the application through your browser and use its features.

---

**Note:** Make sure the required environment variables and dependencies are configured before starting the application.