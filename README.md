# 🏭 Job Order Management System (JODDB Hackathon)

A comprehensive full-stack job order management and technician tracking system designed for manufacturing environments. This system streamlines production workflows, tracks device progress, manages quality inspections, and provides real-time analytics for supervisors and administrators.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.4-blue)
![React](https://img.shields.io/badge/React-18.2-blue)
![PHP](https://img.shields.io/badge/PHP-8.0-purple)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [User Roles](#-user-roles)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Development](#-development)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🎯 Core Functionality

- **Job Order Management**: Create, track, and manage job orders with device tracking
- **Task Assignment**: Assign tasks to technicians with operation templates
- **Real-time Tracking**: Monitor device progress through production stages
- **Quality Control**: Comprehensive inspection system with approval workflows
- **Performance Metrics**: Track efficiency, productivity, and utilization
- **Bottleneck Detection**: Automated alerts for production bottlenecks
- **Activity Logging**: Complete audit trail of all system activities

### 👥 Role-Based Dashboards

- **Admin Dashboard**: System-wide oversight, user management, analytics
- **Supervisor Dashboard**: Team management, work approvals, alerts
- **Planning Engineer Dashboard**: Production planning, metrics analysis, templates
- **Technician Dashboard**: Task management, work logging, device tracking
- **Production Worker Dashboard**: Work logs, task completion, time tracking
- **Quality Inspector Dashboard**: Inspections, quality reports, defect tracking

### 📊 Analytics & Reporting

- Real-time performance metrics
- Efficiency and productivity tracking
- Custom report generation
- Export capabilities (CSV, Excel, PDF)
- Historical data analysis
- Bottleneck identification

### 🔔 Notifications & Alerts

- Task completion notifications
- Approval requests
- Low efficiency alerts
- Bottleneck warnings
- System-wide announcements

## 🛠 Tech Stack

### Frontend
- **React 18.2** - UI framework
- **TypeScript 5.4** - Type safety
- **Vite 4.5** - Build tool and dev server
- **Tailwind CSS 3.4** - Styling
- **React Router 6.14** - Routing
- **React Hook Form 7.45** - Form management
- **Recharts 2.6** - Data visualization
- **React Hot Toast 2.4** - Notifications
- **Lucide React** - Icons

### Backend
- **PHP 8.0+** - Server-side logic
- **MySQL 8.0** - Database
- **PDO** - Database abstraction
- **RESTful API** - API architecture

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Vitest** - Testing framework
- **TypeScript** - Type checking

## 🏗 Architecture

```
Altamayyoz-main/
├── backend/
│   ├── api/              # REST API endpoints
│   ├── config.php        # Database configuration
│   ├── cors.php          # CORS handling
│   ├── router.php        # API routing
│   └── database.sql      # Database schema
├── src/
│   ├── components/       # React components
│   │   ├── auth/        # Authentication components
│   │   ├── common/      # Shared components
│   │   ├── layout/      # Layout components
│   │   └── modals/      # Modal dialogs
│   ├── contexts/        # React contexts
│   ├── pages/           # Page components
│   ├── services/        # API services
│   ├── types/           # TypeScript types
│   └── styles/          # Global styles
├── scripts/             # Utility scripts
└── public/              # Static assets
```

## 👤 User Roles

| Role | Description | Key Permissions |
|------|-------------|-----------------|
| **Admin** | System administrator | Full system access, user management, system settings |
| **Supervisor** | Production supervisor | Team oversight, work approvals, alerts management |
| **Planning Engineer** | Production planner | Job order creation, planning, metrics analysis |
| **Technician** | Field technician | Task completion, device tracking, work logging |
| **Production Worker** | Assembly worker | Work logs, task completion, time tracking |
| **Quality Inspector** | Quality control | Inspections, quality reports, defect tracking |

## 🚀 Installation

### Prerequisites

- **Node.js** 18+ and npm
- **PHP** 8.0 or higher
- **MySQL** 8.0 or higher
- **Apache/Nginx** web server (or PHP built-in server)
- **Composer** (optional, for PHP dependencies)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/joddb-hackathon.git
cd joddb-hackathon/Altamayyoz-main
```

### Step 2: Install Frontend Dependencies

```bash
npm install
```

### Step 3: Database Setup

1. Create a MySQL database:
```sql
CREATE DATABASE technician_management;
```

2. Import the database schema:
```bash
mysql -u root -p technician_management < backend/database.sql
```

Or using MySQL Workbench:
- Open `backend/database.sql`
- Execute the script

### Step 4: Configure Backend

Edit `backend/config.php` with your database credentials:

```php
private $host = 'localhost';
private $db_name = 'technician_management';
private $username = 'your_username';
private $password = 'your_password';
```

### Step 5: Configure Frontend API Proxy

Edit `vite.config.ts` to match your backend path:

```typescript
proxy: {
  '/api': {
    target: 'http://localhost',
    changeOrigin: true,
    rewrite: (path) => path.replace(/^\/api/, '/your-backend-path/api')
  }
}
```

### Step 6: Start Development Servers

**Terminal 1 - Frontend:**
```bash
npm run dev
```

**Terminal 2 - Backend:**
```bash
# Using PHP built-in server
php -S localhost:8000 -t backend

# Or configure Apache/Nginx to serve the backend directory
```

The application will be available at `http://localhost:5173`

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory (if needed):

```env
VITE_API_BASE_URL=http://localhost/api
DB_HOST=localhost
DB_NAME=technician_management
DB_USER=root
DB_PASS=
```

### Default Credentials

After running the database setup, you can use these default accounts:

- **Admin**: `admin` / `password` (change immediately!)
- **Supervisor**: `supervisor1` / `password`
- **Technician**: `tech001` through `tech014` / `password`

⚠️ **Important**: Change all default passwords in production!

### Creating Admin User

Run the SQL script to create an admin user:

```bash
mysql -u root -p technician_management < backend/create_admin.sql
```

Or use the batch file (Windows):
```bash
CREATE_SUPERVISOR.bat
```

## 📖 Usage

### Starting the Application

1. **Start the database server** (MySQL)
2. **Start the backend server** (PHP)
3. **Start the frontend dev server**: `npm run dev`
4. **Open browser**: Navigate to `http://localhost:5173`
5. **Login** with your credentials

### Creating a Job Order

1. Login as **Planning Engineer** or **Admin**
2. Navigate to **Job Orders**
3. Click **Create Job Order**
4. Fill in details:
   - Job Order ID
   - Total Devices
   - Due Date
   - Priority
   - Description
5. Assign to technicians/supervisors
6. Save

### Completing a Task

1. Login as **Technician** or **Production Worker**
2. View assigned tasks on dashboard
3. Click **Complete Task**
4. Enter:
   - Devices completed
   - Actual time
   - Serial numbers
   - Notes (optional)
5. Submit for approval

### Approving Work

1. Login as **Supervisor**
2. Navigate to **Work Approvals**
3. Review pending tasks
4. Approve or reject with comments

### Quality Inspection

1. Login as **Quality Inspector**
2. Navigate to **Pending Inspections**
3. Select inspection point
4. Record results and defects
5. Submit inspection report

## 📡 API Documentation

### Authentication

#### Login
```http
POST /api/auth.php
Content-Type: application/json

{
  "username": "admin",
  "password": "password"
}
```

#### Get Current User
```http
GET /api/whoami.php
```

### Job Orders

#### Get All Job Orders
```http
GET /api/joborders.php
```

#### Create Job Order
```http
POST /api/joborders.php
Content-Type: application/json

{
  "job_order_id": "JO-2024-001",
  "total_devices": 100,
  "due_date": "2024-12-31",
  "priority": "high",
  "description": "Priority order"
}
```

### Tasks

#### Get Tasks
```http
GET /api/tasks.php?technician_id=1
```

#### Complete Task
```http
POST /api/task_completion.php
Content-Type: application/json

{
  "job_order_id": "JO-2024-001",
  "operation": "Assemblage I",
  "devices_completed": 5,
  "actual_time_minutes": 60,
  "serial_numbers": ["SN001", "SN002"]
}
```

### Approvals

#### Get Pending Approvals
```http
GET /api/approvals.php?status=pending
```

#### Approve Task
```http
POST /api/task_approval.php
Content-Type: application/json

{
  "task_id": 1,
  "status": "approved",
  "comments": "Good work"
}
```

### Metrics

#### Get Performance Metrics
```http
GET /api/metrics.php?technician_id=1&date=2024-01-01
```

## 🗄 Database Schema

### Core Tables

- **users**: User accounts and authentication
- **technicians**: Technician profiles and assignments
- **job_orders**: Production job orders
- **tasks**: Individual work tasks
- **device_serial_numbers**: Device tracking
- **performance_metrics**: Performance analytics
- **approvals**: Work approval records
- **alerts**: System alerts and notifications
- **activity_log**: Audit trail

### Key Relationships

```
users (1) ──→ (1) technicians
technicians (1) ──→ (N) tasks
job_orders (1) ──→ (N) tasks
tasks (1) ──→ (N) device_serial_numbers
tasks (1) ──→ (N) approvals
technicians (1) ──→ (N) performance_metrics
```

See `backend/database.sql` for complete schema.

## 💻 Development

### Project Structure

```
src/
├── components/          # Reusable React components
│   ├── auth/          # Authentication components
│   ├── common/        # Shared UI components
│   ├── layout/        # Layout components (Sidebar, Topbar)
│   └── modals/        # Modal dialogs
├── contexts/          # React contexts (Auth, App)
├── pages/            # Page components
│   ├── admin/        # Admin pages
│   ├── supervisor/   # Supervisor pages
│   ├── technician/   # Technician pages
│   ├── planning/     # Planning engineer pages
│   ├── production/   # Production worker pages
│   └── quality/      # Quality inspector pages
├── services/         # API service layer
├── types/           # TypeScript type definitions
└── styles/          # Global CSS
```

### Available Scripts

```bash
# Development
npm run dev          # Start dev server

# Build
npm run build        # Production build

# Code Quality
npm run lint         # Run ESLint
npm run format       # Format with Prettier

# Testing
npm run test         # Run tests

# Utilities
npm run generate-mock # Generate mock data
```

### Code Style

- Use TypeScript for type safety
- Follow React best practices
- Use functional components with hooks
- Follow ESLint and Prettier configurations
- Write meaningful component and variable names

### Adding New Features

1. **Backend API**: Add endpoint in `backend/api/`
2. **Frontend Service**: Add method in `src/services/api.ts`
3. **Type Definitions**: Add types in `src/types/index.ts`
4. **Component**: Create component in appropriate directory
5. **Route**: Add route in `src/App.tsx`

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Contribution Guidelines

- Write clear commit messages
- Follow the existing code style
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built for the JODDB Hackathon
- React team for the amazing framework
- All contributors and testers

## 📞 Support

For issues, questions, or contributions:

- **Issues**: [GitHub Issues](https://github.com/yourusername/joddb-hackathon/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/joddb-hackathon/discussions)

## 🗺 Roadmap

- [ ] Mobile app (React Native)
- [ ] Real-time notifications (WebSockets)
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Dark mode
- [ ] Export to PDF
- [ ] Email notifications
- [ ] Barcode scanning integration
- [ ] IoT device integration
- [ ] Machine learning for bottleneck prediction

---

**Made with ❤️ for the JODDB Hackathon**

