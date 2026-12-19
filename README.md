# Progress Tracker  
Progress tracker app for tracking daily, weekly, monthly, and yearly progress on goals. Intent is for the app to encourage completing goals and building good habits as much as possible.

## Features
- User authentication and authorization
- CRUD operations for goals
- Streak tracking for goal completion
- Ability to track different goal types (numeric, boolean, time, amount)
- Convenient filtering and sorting of goals
- Calendar for viewing progress and historic goal completion status
- 
## Tech stack

### Frontend
- React
- CSS
- TypeScript
- HTML

### Backend
- ASP.NET Core
- C#
- Entity Framework Core

### Database
- PostgreSQL

### Tools
- Docker
- GitHub

## Installation and Setup

### 1. Clone the repo
git clone https://github.com/cartrleitch/FOReimbursements.git

cd FOReimbursements

### 2. Setup environment variables
.env in root

| Variable | Description |
|---|---|
| OPENAI_API_KEY | API key for using OpenAI AI features|
| DB_CONNECTION_STRING | Connection string for DB|
| SmtpSettings__Host | SMTP service host URL |
| SmtpSettings__Port | 587, most likely|
| SmtpSettings__EnableSsl | true, most likely to enable SSL|
| SmtpSettings__Username | Email to be used for sending emails from app |
| SmtpSettings__Password | SMTP password for email |
| Jwt__Key | Key for using JWT |
| Jwt__Issuer | RS25 |
| Jwt__Audience | RS25Client |
| VITE_API_URL | http://localhost:5000 when running locally |
| VITE_BUG_REPORT_EMAIL | Email for receiving bug reports |
| VITE_REIMBURSEMENT_REPORT_EMAIL | Email for receiving reimbursement requests |

### 3. Docker compose up
At root run:
docker compose up --build

## Project Structure
FOReimbursements/  
│  
├── rs25-client/  
│   ├── src/  
│   │   ├── App/  
│   │   ├── Auth/  
│   │   ├── Components/  
│   │   ├── HelperFunctions/  
│   │   ├── services/  
│   │   └── App.tsx  
│   └── package.json  
│  
├── RS25/  
│   ├── Controllers/  
│   ├── Models/  
│   ├── Services/  
│   ├── Data/  
│   └── Program.cs  
│  
├── docs/  
│   └── images/  
│  
└── README.md  

## Screenshots

### Dashboard
![Dashboard](docs/images/reim_dashboard.png)

### Account
![Account](docs/images/reim_account.png)

### AI Autofill from Receipt
![AIAutoFill](docs/images/reim_aiautofill.png)
