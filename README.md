# Task Manager Frontend

This is the frontend for the **Task Manager** application built using **React (Vite)**.

## Tech Stack
- React.js
- Vite
- JavaScript
- CSS

## Features
- Add tasks
- View task list
- Delete tasks
- Loading and error states
- Environment-based API configuration

## Setup Instructions

1. Navigate to frontend folder
```bash
cd frontend
```

2. Install dependencies
```bash
npm install
```

3. Create `.env` file
```env
VITE_API_URL=https://your-backend-url/tasks
```

4. Start development server
```bash
npm run dev
```

App runs on `http://localhost:5173`

## Deployment (Vercel / Netlify)

### Vercel
- Import GitHub repo
- Set environment variable:
```env
VITE_API_URL=https://your-backend-url/tasks
```
- Build command:
```bash
npm run build
```

### Netlify
- Build command: `npm run build`
- Publish directory: `dist`
- Add environment variable in settings

## Notes
Ensure backend is live before connecting frontend.

## Author
Task Manager MERN App