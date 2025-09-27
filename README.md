# AI Resource Optimization Dashboard

A comprehensive full-stack application for optimizing educational resource allocation using AI-driven insights and real-time conflict detection.

## 🏗️ Architecture

- **Frontend**: React + Vite + TypeScript + Tailwind CSS + Radix UI
- **Backend**: Node.js + Express + MongoDB + Socket.IO
- **Database**: MongoDB with Mongoose ODM
- **Real-time Updates**: Socket.IO for live notifications

## ✨ Features

### 🤖 AI-Powered Optimization
- Intelligent classroom scheduling
- Equipment allocation optimization
- Predictive demand analysis
- Conflict detection and resolution

### 📊 Real-time Dashboard
- Live metrics and analytics
- Interactive charts and visualizations
- Resource utilization tracking
- Cost savings analysis

### 🔧 Resource Management
- **Classrooms**: Schedule management, utilization tracking
- **Equipment**: Allocation, maintenance, demand prediction
- **Staff**: Workload optimization, performance tracking
- **Alerts**: Real-time conflict detection and resolution

### 🌐 Real-time Features
- Live notifications via Socket.IO
- Auto-refresh data
- Instant conflict alerts
- AI optimization updates

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18.0.0 or higher
- **MongoDB** 4.4 or higher (running locally or cloud)
- **npm** or **yarn**

### 1. Clone and Setup

```bash
# Navigate to the project directory
cd "C:\\Users\\Manoj\\Downloads\\AI Resource Optimization Dashboard"

# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
npm install
```

### 2. Setup Environment Variables

```bash
# Backend environment (already created in backend/.env)
# Verify the backend/.env file contains:
NODE_ENV=development
PORT=5000
HOST=localhost
MONGODB_URI=mongodb://localhost:27017/ai-resource-optimization
JWT_SECRET=ai-resource-optimization-super-secret-key-2024
FRONTEND_URL=http://localhost:3000
```

### 3. Start MongoDB

Ensure MongoDB is running on your system:

```bash
# Windows (if installed as service)
net start MongoDB

# Or start manually
mongod --dbpath "C:\\data\\db"

# macOS/Linux
brew services start mongodb-community
# or
sudo systemctl start mongod
```

### 4. Seed the Database

```bash
# From the backend directory
cd backend
npm run seed
```

### 5. Start the Application

#### Terminal 1 - Backend Server:
```bash
cd backend
npm run dev
```

#### Terminal 2 - Frontend Development Server:
```bash
# From the main directory
npm run dev
```

### 6. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api
- **Health Check**: http://localhost:5000/health

## 🛠️ Development Commands

### Frontend Commands
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
```

### Backend Commands
```bash
npm run dev          # Start development server with nodemon
npm start            # Start production server
npm run seed         # Seed database with sample data
npm test             # Run tests
```

## 🔌 API Endpoints

### Classrooms
- `GET /api/classrooms` - Get all classrooms
- `GET /api/classrooms/schedules/all` - Get all schedules
- `POST /api/classrooms/schedules` - Create new schedule
- `POST /api/classrooms/schedules/:id/optimize` - AI optimize schedule

### Equipment
- `GET /api/equipment/allocation` - Get equipment allocation
- `GET /api/equipment/predict-demand` - AI demand prediction
- `POST /api/equipment/:id/reallocate` - Reallocate equipment

### Staff
- `GET /api/staff` - Get all staff
- `GET /api/staff/stats/utilization` - Get utilization stats

### Alerts
- `GET /api/alerts` - Get all alerts
- `GET /api/alerts/active` - Get active alerts only
- `PUT /api/alerts/:id/acknowledge` - Acknowledge alert
- `PUT /api/alerts/:id/resolve` - Resolve alert
- `PUT /api/alerts/:id/auto-resolve` - AI auto-resolve alert

### Metrics
- `GET /api/metrics` - Get dashboard metrics

## 🎯 Key Features Demo

### 1. Classroom Scheduling
- Navigate to "Classroom Scheduling" tab
- Click "Create Schedule" to add new classes
- Use "AI Optimize" buttons to improve efficiency
- Watch real-time notifications for conflicts

### 2. Equipment Management
- Go to "Equipment Allocation" tab
- View current allocation and utilization
- Click "Predict Demand" for AI insights
- Try "Bulk Optimization" for system-wide improvements

### 3. Real-time Alerts
- Monitor "Alert Management" for conflicts
- Use "Auto-Resolve" for AI-powered resolution
- Acknowledge or manually resolve alerts

### 4. Interactive Dashboard
- "Interactive Demo" showcases all features
- Real-time metrics on the "Overview" tab
- Live charts and utilization tracking

## 🐛 Troubleshooting

### MongoDB Connection Issues
```bash
# Check MongoDB status
mongo --eval "db.adminCommand('ismaster')"

# Or check if MongoDB process is running
tasklist | findstr mongod     # Windows
ps aux | grep mongod          # macOS/Linux
```

### Port Conflicts
If ports 3000 or 5000 are in use:
```bash
# Check what's using the port
netstat -ano | findstr :3000   # Windows
lsof -i :3000                  # macOS/Linux

# Kill the process if needed
taskkill /PID <process_id> /F   # Windows
kill -9 <process_id>            # macOS/Linux
```

### Backend API Errors
1. Ensure MongoDB is running
2. Check backend/.env configuration
3. Verify all dependencies are installed
4. Check backend logs for specific errors

### Frontend Connection Issues
1. Verify backend is running on port 5000
2. Check browser console for CORS errors
3. Ensure API_BASE_URL in apiService.js is correct

## 📊 Sample Data

The database seeder creates:
- 4 classrooms with different capacities and equipment
- Sample equipment (computers, projectors, lab instruments)
- 3 staff members with different roles
- Pre-configured schedules and conflicts
- Active alerts for demonstration

## 🔐 Security Features

- JWT authentication (development mode allows bypass)
- CORS protection
- Rate limiting
- Helmet.js security headers
- Input validation
- Error handling

---

**Happy optimizing! 🎯**
  