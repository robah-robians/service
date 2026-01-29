# FundiPro Quick Start Guide

## Step 1: Install Dependencies

```bash
cd backend
npm install
```

## Step 2: Configure Database

1. Create MySQL database or let the app create it automatically
2. Edit `backend/.env` file with your MySQL credentials:

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=smartservice
```

## Step 3: Start Backend Server

```bash
cd backend
npm start
```

The server will:
- Create the database if it doesn't exist
- Create all required tables
- Start on port 3000

## Step 4: Seed Initial Data

Open a new terminal and run:

```bash
# Create admin user
cd backend
node utils/createAdmin.js

# Seed service categories
node utils/seedServices.js
```

## Step 5: Open Frontend

Simply open `frontend/index.html` in your web browser.

Or use a local server:
```bash
cd frontend
npx http-server -p 8080
```

Then visit: http://localhost:8080

## Step 6: Login

### Admin Login
- Email: admin@fundipro.com
- Password: admin123

### Test the System

1. **Register as Client**
   - Go to homepage
   - Click "Register"
   - Select "Client"
   - Fill in details

2. **Register as Provider**
   - Click "Register"
   - Select "Service Provider"
   - Fill in details including National ID

3. **Provider Verification**
   - Login as provider
   - Go to "Verification" section
   - Upload National ID (front & back)
   - Upload professional certificate
   - Add bank account details
   - Logout

4. **Admin Verification**
   - Login as admin
   - Go to "Provider Verification"
   - Approve the provider

5. **Book a Service**
   - Login as client
   - Click "Book a Service"
   - Select service category
   - Enter address and coordinates
   - Submit booking

6. **Accept & Complete Service**
   - Login as provider
   - Go to "Service Requests"
   - Accept the request
   - Go to "Active Jobs"
   - Start the service
   - Complete the service

7. **Check Earnings**
   - Provider can see earnings in wallet
   - Request withdrawal to bank account

8. **Process Withdrawal**
   - Login as admin
   - Go to "Withdrawals"
   - Approve the withdrawal

## API Testing with Postman/cURL

### Register Client
```bash
curl -X POST http://localhost:3000/api/auth/register/client \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "John Doe",
    "email": "john@example.com",
    "phone": "0712345678",
    "password": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Get Services
```bash
curl http://localhost:3000/api/admin/services
```

## Troubleshooting

### Database Connection Error
- Check MySQL is running
- Verify credentials in `.env`
- Ensure MySQL user has CREATE DATABASE permission

### Port Already in Use
- Change PORT in `.env` file
- Or kill process using port 3000:
  ```bash
  # Windows
  netstat -ano | findstr :3000
  taskkill /PID <PID> /F
  ```

### File Upload Error
- Ensure `backend/uploads` directory exists
- Check file permissions

### CORS Error
- Backend already has CORS enabled
- Ensure API_URL in frontend JS files points to correct backend URL

## Project Structure

```
servicelink/
├── backend/
│   ├── config/
│   │   ├── database.js
│   │   └── schema.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── serviceController.js
│   │   ├── providerController.js
│   │   ├── adminController.js
│   │   └── chatController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── upload.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── serviceRoutes.js
│   │   ├── providerRoutes.js
│   │   ├── adminRoutes.js
│   │   └── chatRoutes.js
│   ├── utils/
│   │   ├── createAdmin.js
│   │   └── seedServices.js
│   ├── .env
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/
    │   └── js/
    │       ├── auth.js
    │       ├── client.js
    │       ├── provider.js
    │       └── admin.js
    ├── index.html
    ├── client-dashboard.html
    ├── provider-dashboard.html
    └── admin-dashboard.html
```

## Next Steps

1. Customize service categories
2. Add more payment methods
3. Implement real-time chat with Socket.io
4. Add email notifications
5. Implement SMS notifications
6. Add Google Maps integration
7. Create mobile app

## Support

For help, contact: support@fundipro.com
