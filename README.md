# Progress Tracker
Progress tracker app for tracking daily, weekly, monthly, and yearly progress on goals. Intent is for the app to encourage completing goals and building good habits as much as possible.

Deployed at https://progress.carterleitch.dev/

## Features
- Multi-user authentication and authorization
- CRUD operations for goals
- Streak tracking for goal completion
- Ability to track different goal types (numeric, boolean, time, amount)
- Convenient filtering and sorting of goals
- Calendar for viewing progress and historic goal completion status
- Mobile compatiblity
  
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
git clone https://github.com/cartrleitch/ProgressTracker.git

cd ProgressTracker

### 2. Setup environment variables
.env in root

| Variable | Description |
|---|---|
| POSTGRES_PASSWORD | Database password |
| CLOUDFLARE_TUNNEL_TOKEN | Cloudflare tunnel token for using Cloudflare in production|

### 3. Docker compose up
At root run:
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d –build

Show logs:
docker compose logs -f cloudflared
Docker compose logs -f server

## Project Structure
ProgressTracker/  
│  
├── progresstracker.client/  
│   ├── src/  
│   │   ├── App/  
│   │   ├── services/  
│   │   ├── styles/  
│   │   └── App.tsx  
│   └── package.json  
│  
├── ProgressTracker.Server/  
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
![Dashboard](docs/images/pt_dashboard.png)

### Calendar
![Calendar](docs/images/pt_calendar.png)

### Add Goal Item
![Add](docs/images/pt_add.png)

### Mobile Compatibility
![Mobile](docs/images/pt_mobile.png)

## Planned Features

- Notification as reminders to complete goals or submit status
- Badges and achievements for certain accomplishments
- Better account management support
