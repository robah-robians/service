# Payment Troubleshooting Guide

## Common Payment Issues and Solutions

### 1. "Payment Failed - Payment processing failed"

**Possible Causes:**
- Backend server is not running
- Database connection issues
- User not logged in as client
- Missing booking data

**Solutions:**

#### Step 1: Start Backend Server
1. Double-click `start-backend.bat` in the project root
2. Or manually run:
   ```bash
   cd backend
   npm install
   npm start
   ```
3. Verify server is running on port 5000

#### Step 2: Check Database Connection
1. Ensure MySQL is running on port 3307
2. Verify database credentials in `backend/.env`:
   ```
   DB_HOST=localhost
   DB_PORT=3307
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=smartservice
   ```

#### Step 3: Verify User Login
1. Make sure you're logged in as a CLIENT (not provider/admin)
2. Check browser localStorage for 'token'
3. If no token, login again at index.html

#### Step 4: Check Booking Data
1. Ensure all booking parameters are passed correctly
2. Required fields: providerId, serviceAddress, totalAmount

### 2. "Cannot connect to server"

**Solution:**
- Start the backend server using `start-backend.bat`
- Check if port 5000 is available
- Verify API_URL in frontend files points to `http://localhost:5000/api`

### 3. "Access denied" or 403 Error

**Solution:**
- Login as a CLIENT user (not provider or admin)
- Providers and admins cannot make payments

### 4. "Invalid phone number format"

**Solution:**
- Use format: 254XXXXXXXXX (e.g., 254700123456)
- Remove spaces, dashes, or other characters

### 5. Database Table Errors

**Solution:**
1. Run database setup:
   ```bash
   cd backend
   node server.js
   ```
2. This will automatically create all required tables

## Testing Payment Flow

1. **Register as Client:**
   - Go to client-register.html
   - Fill all required fields
   - Complete registration

2. **Login:**
   - Use client credentials at index.html
   - Verify you see client dashboard

3. **Book Service:**
   - Go to services.html
   - Click "Book Now" on any service
   - Fill booking form completely

4. **Make Payment:**
   - Choose M-Pesa or Card payment
   - Fill payment details
   - Submit payment

## Error Codes Reference

- **400**: Missing required information
- **401**: Not authenticated (need to login)
- **403**: Access denied (wrong user role)
- **404**: Resource not found
- **500**: Server error (check backend logs)

## Contact Support

If issues persist, check the browser console (F12) for detailed error messages.