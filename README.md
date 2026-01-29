# FundiPro - Professional Service Platform

A complete service marketplace platform connecting clients with verified professional service providers.

## Features

### Client Features
- Register and login
- Book services with location
- Track bookings in real-time
- Chat with providers
- Contact customer support
- Rate and review providers

### Provider Features
- Register with identity verification
- Upload National ID and professional certificates
- Add bank account details (bank transfer only)
- Accept service requests
- Start/complete services with timer
- Earn money and request withdrawals
- Chat with clients and support

### Admin Features
- Verify providers
- Manage service categories
- Monitor all bookings
- Process withdrawals
- View platform statistics
- 10% automatic commission on all services

## Technology Stack

### Backend
- Node.js + Express
- MySQL Database
- JWT Authentication
- Multer for file uploads
- bcryptjs for password hashing

### Frontend
- HTML5
- TailwindCSS
- Vanilla JavaScript
- Fetch API

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MySQL (v8 or higher)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
Edit `.env` file with your database credentials:
```
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=smartservice
JWT_SECRET=fundipro_secret_key_2024
COMMISSION_RATE=0.10
```

4. Start the server:
```bash
npm start
```

The server will automatically create the database and tables on first run.

### Frontend Setup

1. Open `frontend/index.html` in a web browser
2. Or use a local server:
```bash
cd frontend
npx http-server -p 8080
```

Then visit: http://localhost:8080

## Database Schema

The system uses MySQL with the following main tables:
- users
- client_profiles
- provider_profiles
- provider_documents
- professional_certificates
- provider_bank_accounts
- service_categories
- service_requests
- service_timers
- payments
- provider_wallets
- withdrawals
- support_tickets
- chats
- messages
- reviews

## API Endpoints

### Authentication
- POST `/api/auth/register/client` - Register client
- POST `/api/auth/register/provider` - Register provider
- POST `/api/auth/login` - Login

### Services
- POST `/api/services/request` - Create service request
- GET `/api/services/nearby` - Get nearby requests (provider)
- POST `/api/services/accept/:requestId` - Accept request
- POST `/api/services/start/:requestId` - Start service
- POST `/api/services/complete/:requestId` - Complete service
- GET `/api/services/client/bookings` - Get client bookings
- GET `/api/services/provider/jobs` - Get provider jobs

### Provider
- POST `/api/provider/documents` - Upload documents
- POST `/api/provider/certificate` - Upload certificate
- POST `/api/provider/bank` - Add bank account
- GET `/api/provider/wallet` - Get wallet balance
- POST `/api/provider/withdraw` - Request withdrawal
- GET `/api/provider/profile` - Get profile
- POST `/api/provider/services` - Select services

### Admin
- GET `/api/admin/providers/pending` - Get pending providers
- POST `/api/admin/providers/verify/:providerId` - Verify provider
- POST `/api/admin/services` - Create service category
- GET `/api/admin/services` - Get all services
- GET `/api/admin/bookings` - Get all bookings
- GET `/api/admin/withdrawals` - Get pending withdrawals
- POST `/api/admin/withdrawals/:withdrawalId` - Process withdrawal
- GET `/api/admin/stats` - Get dashboard statistics

### Chat & Support
- POST `/api/chat/message` - Send message
- GET `/api/chat/messages/:chatId` - Get chat messages
- GET `/api/chat/chats` - Get user chats
- POST `/api/chat/ticket` - Create support ticket
- GET `/api/chat/tickets` - Get user tickets

## Usage

### For Clients
1. Register as a client
2. Login to access dashboard
3. Click "Book a Service"
4. Select service, enter address and location
5. Wait for provider to accept
6. Track service progress
7. Pay after completion

### For Providers
1. Register as a provider
2. Upload National ID (front & back)
3. Upload professional certificate
4. Add bank account details
5. Wait for admin verification
6. Accept service requests
7. Complete services and earn money
8. Request withdrawals to bank account

### For Admins
1. Login with admin credentials
2. Verify pending providers
3. Create service categories
4. Monitor bookings
5. Process withdrawal requests
6. View platform statistics

## Default Admin Account

To create an admin account, manually insert into the database:

```sql
INSERT INTO users (id, role, full_name, email, phone, password_hash) 
VALUES (UUID(), 'admin', 'Admin User', 'admin@fundipro.com', '0700000000', '$2a$10$...');
```

Or register as client and manually change role to 'admin' in database.

## Commission System

- Automatic 10% commission on all completed services
- Commission = Total Amount × 0.10
- Provider receives 90% of total amount
- Commission tracked in payments table

## Payment Calculation

```
Total Cost = Base Fee + (Time Rate × Duration) + (Distance Rate × Distance) + Approved Extras
Commission = Total Cost × 10%
Provider Amount = Total Cost - Commission
```

## Security Features

- Password hashing with bcryptjs
- JWT token authentication
- Role-based access control
- File upload validation
- SQL injection prevention with parameterized queries

## File Uploads

Uploaded files are stored in `backend/uploads/` directory:
- National ID documents
- Professional certificates
- Maximum file size: 5MB
- Allowed formats: JPG, PNG, PDF

## Support

For issues or questions, contact: support@fundipro.com

## License

Proprietary - All rights reserved
