# Gene Backend

## Setup Instructions

1. Extract this zip file
2. Open terminal inside `backend` folder
3. Run: npm install
4. Edit `.env` file - add your MongoDB URI and JWT secret
5. Run: node server.js

## API Endpoints

- POST /api/auth/signup
- POST /api/auth/login
- POST /api/analyses/save  (requires token)
- GET  /api/analyses/history (requires token)
- GET  /api/admin/users (requires admin token)
