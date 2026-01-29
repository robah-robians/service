# FundiPro Testing Guide

## Manual Testing Checklist

### 1. Authentication Tests

#### Client Registration
- [ ] Register with valid details
- [ ] Try duplicate email (should fail)
- [ ] Try duplicate phone (should fail)
- [ ] Verify password is hashed in database

#### Provider Registration
- [ ] Register with National ID number
- [ ] Verify provider_profile created
- [ ] Verify provider_wallet created with 0 balance

#### Login
- [ ] Login with correct credentials
- [ ] Login with wrong password (should fail)
- [ ] Login with non-existent email (should fail)
- [ ] Verify JWT token is returned
- [ ] Verify user role is correct

### 2. Provider Verification Tests

#### Document Upload
- [ ] Upload National ID front image
- [ ] Upload National ID back image
- [ ] Try uploading non-image file (should fail)
- [ ] Try uploading file > 5MB (should fail)
- [ ] Verify files saved in uploads directory

#### Certificate Upload
- [ ] Upload certificate with details
- [ ] Verify certificate_title saved
- [ ] Verify issuing_institution saved
- [ ] Verify issue_date saved

#### Bank Account
- [ ] Add bank account details
- [ ] Verify all required fields saved
- [ ] Try adding without required fields (should fail)

#### Admin Verification
- [ ] Admin views pending providers
- [ ] Admin approves provider
- [ ] Verify verification_status = 'approved'
- [ ] Verify verified = true
- [ ] Admin rejects provider
- [ ] Verify verification_status = 'rejected'

### 3. Service Category Tests

#### Create Service
- [ ] Admin creates service category
- [ ] Verify base_fee saved
- [ ] Verify time_rate saved
- [ ] Verify distance_rate saved

#### List Services
- [ ] Get all service categories
- [ ] Verify all fields returned

### 4. Service Booking Tests

#### Create Booking
- [ ] Client creates service request
- [ ] Verify service_address required
- [ ] Verify latitude required
- [ ] Verify longitude required
- [ ] Verify status = 'pending'

#### Provider Views Requests
- [ ] Provider sees nearby requests
- [ ] Only sees requests for their services
- [ ] Doesn't see accepted requests

#### Accept Request
- [ ] Provider accepts request
- [ ] Verify status = 'accepted'
- [ ] Verify provider_id set
- [ ] Verify chat created
- [ ] Verify chat_participants created

### 5. Service Execution Tests

#### Start Service
- [ ] Provider starts service
- [ ] Verify status = 'ongoing'
- [ ] Verify service_timer created
- [ ] Verify start_time set

#### Complete Service
- [ ] Provider completes service
- [ ] Verify status = 'completed'
- [ ] Verify end_time set
- [ ] Verify duration_minutes calculated
- [ ] Verify payment record created
- [ ] Verify total_amount calculated correctly
- [ ] Verify commission = total × 0.10
- [ ] Verify provider_amount = total - commission
- [ ] Verify wallet balance increased

### 6. Payment Calculation Tests

#### Test Calculation
```
Given:
- Base Fee: 500
- Time Rate: 10/min
- Distance Rate: 20/km
- Duration: 60 minutes
- Distance: 5 km

Expected:
- Total: 500 + (10 × 60) + (20 × 5) = 1,200
- Commission: 1,200 × 0.10 = 120
- Provider: 1,200 - 120 = 1,080
```

- [ ] Verify calculation matches expected
- [ ] Test with different values
- [ ] Test with extras

### 7. Wallet & Withdrawal Tests

#### Check Wallet
- [ ] Provider views wallet balance
- [ ] Verify balance matches payments

#### Request Withdrawal
- [ ] Provider requests withdrawal
- [ ] Verify amount deducted from wallet
- [ ] Verify withdrawal status = 'pending'
- [ ] Try withdrawing more than balance (should fail)

#### Process Withdrawal
- [ ] Admin views pending withdrawals
- [ ] Admin approves withdrawal
- [ ] Verify status = 'processed'
- [ ] Admin rejects withdrawal
- [ ] Verify status = 'failed'
- [ ] Verify amount returned to wallet

### 8. Chat & Support Tests

#### Send Message
- [ ] Client sends message in chat
- [ ] Provider sends message in chat
- [ ] Verify message saved
- [ ] Verify sender_id correct

#### View Messages
- [ ] Get chat messages
- [ ] Verify messages in order
- [ ] Verify sender names included

#### Create Support Ticket
- [ ] Client creates ticket
- [ ] Provider creates ticket
- [ ] Verify ticket created
- [ ] Verify support chat created

#### Resolve Ticket
- [ ] Support resolves ticket
- [ ] Verify status = 'resolved'
- [ ] Verify resolved_at set

### 9. Admin Dashboard Tests

#### Statistics
- [ ] View total clients
- [ ] View total providers
- [ ] View total bookings
- [ ] View total revenue
- [ ] Verify counts are accurate

#### View All Bookings
- [ ] Admin sees all bookings
- [ ] Verify client names shown
- [ ] Verify provider names shown
- [ ] Verify service names shown

### 10. Authorization Tests

#### Client Endpoints
- [ ] Client can create booking
- [ ] Client can view own bookings
- [ ] Client cannot access provider endpoints
- [ ] Client cannot access admin endpoints

#### Provider Endpoints
- [ ] Provider can view nearby requests
- [ ] Provider can accept requests
- [ ] Provider can view own jobs
- [ ] Provider cannot access admin endpoints
- [ ] Provider cannot access other provider's data

#### Admin Endpoints
- [ ] Admin can verify providers
- [ ] Admin can create services
- [ ] Admin can view all data
- [ ] Non-admin cannot access admin endpoints

### 11. Security Tests

#### JWT Token
- [ ] Request without token (should fail)
- [ ] Request with invalid token (should fail)
- [ ] Request with expired token (should fail)
- [ ] Request with valid token (should succeed)

#### Password Security
- [ ] Verify passwords are hashed
- [ ] Verify plain passwords not stored
- [ ] Verify bcrypt used

#### File Upload Security
- [ ] Try uploading .exe file (should fail)
- [ ] Try uploading .php file (should fail)
- [ ] Only images and PDFs allowed

### 12. Error Handling Tests

#### Database Errors
- [ ] Duplicate email registration
- [ ] Foreign key violations
- [ ] Invalid UUIDs

#### Validation Errors
- [ ] Missing required fields
- [ ] Invalid data types
- [ ] Out of range values

#### Business Logic Errors
- [ ] Insufficient wallet balance
- [ ] Unverified provider accepting jobs
- [ ] Accepting already accepted request

## API Testing with cURL

### Register Client
```bash
curl -X POST http://localhost:3000/api/auth/register/client \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Test Client",
    "email": "client@test.com",
    "phone": "0712345678",
    "password": "test123"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "client@test.com",
    "password": "test123"
  }'
```

### Create Booking (with token)
```bash
curl -X POST http://localhost:3000/api/services/request \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "service_id": "SERVICE_UUID",
    "service_address": "123 Main St, Nairobi",
    "landmark": "Near City Mall",
    "client_lat": -1.286389,
    "client_lng": 36.817223
  }'
```

### Get Services
```bash
curl http://localhost:3000/api/admin/services
```

## Database Testing

### Check User Created
```sql
SELECT * FROM users WHERE email = 'client@test.com';
```

### Check Provider Wallet
```sql
SELECT * FROM provider_wallets WHERE provider_id = 'PROVIDER_UUID';
```

### Check Payment Calculation
```sql
SELECT 
  sr.id,
  p.total_amount,
  p.commission,
  p.provider_amount,
  (p.total_amount * 0.10) as expected_commission,
  (p.total_amount - p.commission) as expected_provider_amount
FROM service_requests sr
JOIN payments p ON sr.id = p.service_request_id
WHERE sr.status = 'completed';
```

### Check Wallet Balance
```sql
SELECT 
  pw.provider_id,
  pw.balance,
  SUM(p.provider_amount) as total_earned
FROM provider_wallets pw
LEFT JOIN service_requests sr ON pw.provider_id = sr.provider_id
LEFT JOIN payments p ON sr.id = p.service_request_id
WHERE sr.status = 'completed'
GROUP BY pw.provider_id;
```

## Performance Testing

### Load Test Endpoints
- [ ] 100 concurrent login requests
- [ ] 50 concurrent booking requests
- [ ] Database query performance
- [ ] File upload speed

### Database Optimization
- [ ] Check query execution time
- [ ] Verify indexes on foreign keys
- [ ] Test with 1000+ records

## Integration Testing

### Complete Flow Test
1. Register client
2. Register provider
3. Provider uploads documents
4. Admin verifies provider
5. Client creates booking
6. Provider accepts booking
7. Provider starts service
8. Provider completes service
9. Verify payment calculated
10. Verify wallet updated
11. Provider requests withdrawal
12. Admin processes withdrawal

### Expected Results
- [ ] All steps complete without errors
- [ ] Data consistent across tables
- [ ] Wallet balance correct
- [ ] Commission calculated correctly

## Browser Testing

### Compatibility
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge

### Responsive Design
- [ ] Desktop (1920x1080)
- [ ] Laptop (1366x768)
- [ ] Tablet (768x1024)
- [ ] Mobile (375x667)

### Frontend Functionality
- [ ] Login form works
- [ ] Registration form works
- [ ] Dashboard loads
- [ ] Sidebar navigation works
- [ ] Forms submit correctly
- [ ] Data displays correctly

## Bug Tracking Template

```
Bug ID: #001
Title: [Brief description]
Severity: Critical/High/Medium/Low
Steps to Reproduce:
1. 
2. 
3. 
Expected Result: 
Actual Result: 
Environment: Browser/OS
Screenshots: [if applicable]
```

## Test Results Log

```
Date: [DATE]
Tester: [NAME]
Version: 1.0.0

Authentication Tests: ✅ PASS / ❌ FAIL
Provider Verification: ✅ PASS / ❌ FAIL
Service Booking: ✅ PASS / ❌ FAIL
Payment Calculation: ✅ PASS / ❌ FAIL
Wallet & Withdrawals: ✅ PASS / ❌ FAIL
Chat & Support: ✅ PASS / ❌ FAIL
Admin Functions: ✅ PASS / ❌ FAIL
Security: ✅ PASS / ❌ FAIL

Notes:
[Any issues or observations]
```

## Automated Testing (Future)

### Unit Tests (Jest/Mocha)
```javascript
describe('Payment Calculation', () => {
  it('should calculate 10% commission', () => {
    const total = 1000;
    const commission = total * 0.10;
    expect(commission).toBe(100);
  });
});
```

### API Tests (Supertest)
```javascript
describe('POST /api/auth/login', () => {
  it('should return token on valid credentials', async () => {
    const res = await request(app)
      .post('/api/auth/login')
      .send({ email: 'test@test.com', password: 'test123' });
    expect(res.status).toBe(200);
    expect(res.body).toHaveProperty('token');
  });
});
```

## Testing Checklist Summary

- [ ] All authentication flows tested
- [ ] Provider verification complete
- [ ] Service booking works end-to-end
- [ ] Payment calculations accurate
- [ ] Wallet system functional
- [ ] Withdrawals process correctly
- [ ] Chat system operational
- [ ] Admin functions working
- [ ] Security measures verified
- [ ] Error handling tested
- [ ] Database integrity confirmed
- [ ] Frontend responsive
- [ ] Cross-browser compatible
- [ ] Performance acceptable

## Sign-off

```
Tested by: _______________
Date: _______________
Status: ✅ APPROVED / ❌ NEEDS WORK
```
