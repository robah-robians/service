# FundiPro System Documentation

## System Overview

FundiPro is a professional service marketplace platform that connects clients with verified service providers. The system ensures professional competency verification, fair pricing, secure bank-only payouts, and real-time communication.

## Core Features

### 1. User Management
- **4 User Roles**: Client, Provider, Admin, Support
- JWT-based authentication
- Role-based access control
- Secure password hashing with bcryptjs

### 2. Provider Verification System
- National ID verification (front & back images)
- Professional certificate upload
- Admin approval workflow
- Providers cannot accept jobs until verified

### 3. Service Booking System
- Location-based service requests
- Mandatory address and GPS coordinates
- Real-time service tracking
- Status flow: pending → accepted → ongoing → completed

### 4. Pricing & Payment Model
```
Total Cost = Base Fee + (Time Rate × Duration) + (Distance Rate × Distance) + Extras
Commission = Total Cost × 10%
Provider Earnings = Total Cost - Commission
```

### 5. Provider Wallet & Withdrawals
- Automatic wallet updates after service completion
- Bank transfer only (no mobile money)
- Withdrawal request system
- Admin approval for withdrawals

### 6. Communication System
- Client ↔ Provider chat
- Client ↔ Support chat
- Provider ↔ Support chat
- All chats linked to service requests

### 7. Customer Support
- Ticket creation system
- Issue categories
- Support agent assignment
- Resolution tracking

## Database Schema

### Core Tables

#### users
- Stores all system users (clients, providers, admin, support)
- Fields: id, role, full_name, email, phone, password_hash

#### client_profiles
- Extended client information
- Fields: user_id, default_address

#### provider_profiles
- Provider-specific data
- Fields: user_id, national_id_number, verification_status, verified, rating, availability

#### provider_documents
- Stores uploaded documents
- Types: id_front, id_back, certificate

#### professional_certificates
- Professional certification details
- Fields: certificate_title, issuing_institution, issue_date, file_url

#### provider_bank_accounts
- Bank account information for payouts
- Fields: bank_name, branch_name, account_holder_name, account_number, bank_code, swift_code

#### service_categories
- Available service types
- Fields: name, base_fee, time_rate, distance_rate

#### service_requests
- Client booking requests
- Fields: client_id, provider_id, service_id, service_address, landmark, lat, lng, status

#### service_timers
- Tracks service duration
- Fields: service_request_id, start_time, end_time, duration_minutes

#### payments
- Payment records
- Fields: service_request_id, total_amount, commission, provider_amount, payment_status

#### provider_wallets
- Provider earnings balance
- Fields: provider_id, balance

#### withdrawals
- Withdrawal requests
- Fields: provider_id, bank_account_id, amount, status

## API Architecture

### Authentication Endpoints
- `POST /api/auth/register/client` - Client registration
- `POST /api/auth/register/provider` - Provider registration
- `POST /api/auth/login` - User login

### Service Management
- `POST /api/services/request` - Create booking (Client)
- `GET /api/services/nearby` - Get available requests (Provider)
- `POST /api/services/accept/:id` - Accept request (Provider)
- `POST /api/services/start/:id` - Start service timer (Provider)
- `POST /api/services/complete/:id` - Complete & calculate payment (Provider)

### Provider Operations
- `POST /api/provider/documents` - Upload ID documents
- `POST /api/provider/certificate` - Upload certificate
- `POST /api/provider/bank` - Add bank account
- `GET /api/provider/wallet` - Check balance
- `POST /api/provider/withdraw` - Request withdrawal

### Admin Operations
- `GET /api/admin/providers/pending` - List unverified providers
- `POST /api/admin/providers/verify/:id` - Approve/reject provider
- `POST /api/admin/services` - Create service category
- `GET /api/admin/withdrawals` - List pending withdrawals
- `POST /api/admin/withdrawals/:id` - Process withdrawal

## Business Logic

### Service Request Flow
1. Client creates service request with location
2. System finds providers offering that service
3. Provider accepts request
4. Chat channel opens between client & provider
5. Provider starts service (timer begins)
6. Provider completes service (timer stops)
7. System calculates total cost
8. 10% commission deducted
9. Provider wallet credited with 90%
10. Client can rate provider

### Provider Verification Flow
1. Provider registers with National ID number
2. Provider uploads ID front & back images
3. Provider uploads professional certificate
4. Provider adds bank account details
5. Admin reviews documents
6. Admin approves or rejects
7. If approved, provider can accept jobs

### Withdrawal Flow
1. Provider requests withdrawal
2. Amount deducted from wallet immediately
3. Admin reviews withdrawal request
4. Admin processes bank transfer
5. If failed, amount returned to wallet

## Security Measures

### Authentication
- JWT tokens with 24-hour expiry
- Password hashing with bcrypt (10 rounds)
- Token validation on protected routes

### Authorization
- Role-based middleware
- Route-level access control
- User can only access their own data

### Data Validation
- Input sanitization
- File type validation (images & PDFs only)
- File size limits (5MB max)
- SQL injection prevention (parameterized queries)

### File Security
- Unique filenames (UUID-based)
- Separate uploads directory
- File type restrictions

## Frontend Architecture

### Pages
1. **index.html** - Landing page with login/register
2. **client-dashboard.html** - Client interface
3. **provider-dashboard.html** - Provider interface
4. **admin-dashboard.html** - Admin interface

### JavaScript Modules
1. **auth.js** - Authentication logic
2. **client.js** - Client dashboard functionality
3. **provider.js** - Provider dashboard functionality
4. **admin.js** - Admin dashboard functionality

### State Management
- LocalStorage for token & user data
- Session-based authentication
- Automatic logout on token expiry

## Commission System

### Automatic Calculation
- Commission rate: 10% (configurable in .env)
- Applied to every completed service
- Deducted before provider payout

### Example Calculation
```
Service: Plumbing
Base Fee: KES 500
Time: 60 minutes @ KES 10/min = KES 600
Distance: 5 km @ KES 20/km = KES 100
Total: KES 1,200
Commission (10%): KES 120
Provider Receives: KES 1,080
```

## Payment Methods

### Current Implementation
- Card payments (simulated)
- Bank transfers for withdrawals

### Future Enhancements
- M-Pesa integration
- PayPal support
- Stripe integration
- Multiple payment gateways

## Scalability Considerations

### Database
- UUID primary keys for distributed systems
- Indexed foreign keys
- Optimized queries with JOINs

### Backend
- Stateless API design
- Connection pooling
- Environment-based configuration

### Frontend
- Modular JavaScript
- Lazy loading potential
- CDN for static assets

## Monitoring & Logging

### Current Implementation
- Console logging
- Error tracking in try-catch blocks

### Recommended Additions
- Winston for structured logging
- Error tracking service (Sentry)
- Performance monitoring (New Relic)
- Database query logging

## Testing Strategy

### Unit Tests
- Controller functions
- Authentication middleware
- Payment calculations

### Integration Tests
- API endpoints
- Database operations
- File uploads

### E2E Tests
- Complete booking flow
- Provider verification
- Withdrawal process

## Deployment Guide

### Backend Deployment
1. Set up MySQL database
2. Configure environment variables
3. Install dependencies
4. Run database migrations
5. Start Node.js server

### Frontend Deployment
1. Upload HTML/CSS/JS files
2. Configure API endpoint
3. Set up CDN (optional)
4. Enable HTTPS

### Recommended Platforms
- Backend: AWS EC2, Heroku, DigitalOcean
- Database: AWS RDS, MySQL Cloud
- Frontend: Netlify, Vercel, AWS S3
- File Storage: AWS S3, Cloudinary

## Maintenance

### Regular Tasks
- Database backups (daily)
- Log rotation
- Security updates
- Performance monitoring

### Database Maintenance
```sql
-- Backup
mysqldump -u root -p smartservice > backup.sql

-- Restore
mysql -u root -p smartservice < backup.sql

-- Optimize tables
OPTIMIZE TABLE service_requests, payments, messages;
```

## Future Enhancements

### Phase 2
- Real-time chat with Socket.io
- Push notifications
- Email notifications
- SMS alerts
- Google Maps integration

### Phase 3
- Mobile apps (iOS & Android)
- Provider ratings & reviews
- Advanced search & filters
- Service packages
- Subscription plans

### Phase 4
- AI-powered provider matching
- Predictive pricing
- Analytics dashboard
- Multi-language support
- Multi-currency support

## Support & Maintenance

### Contact
- Technical Support: support@fundipro.com
- Admin Issues: admin@fundipro.com

### Documentation Updates
This documentation should be updated with:
- New features
- API changes
- Security patches
- Performance improvements

## License

Proprietary - All rights reserved by FundiPro
