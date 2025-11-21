# 🏥 Community Health Service Platform

A comprehensive MERN Stack platform for managing community health services with integrated payment systems (M-Pesa), insurance support (NSSF/SHA), and AI-powered health assistance.

## ✨ Features

### 👥 User Management
- **Sign-up/Sign-in** for healthcare workers:
  - 👨‍⚕️ Doctors
  - 👩‍⚕️ Nurses
  - 🏃 Community Health Workers
- Role-based access control
- Secure JWT authentication

### 🏥 Patient Management
- Patient registration with detailed information:
  - Personal details (name, age, gender, contact)
  - Medical information (sickness, symptoms, diagnosis)
  - Medical history tracking
  - Current medications
- Patient search and filtering
- Visit history tracking
- Assigned healthcare worker management

### 💳 Payment Integration
- **M-Pesa Integration**
  - STK Push for instant payments
  - Real-time payment status tracking
  - Callback handling for payment confirmation
- **Cash Payments**
  - Direct cash payment recording
- **Insurance Claims**
  - Automated claim submission
  - Claim status tracking

### 🏛️ Insurance Integration
- **NSSF** (National Social Security Fund)
  - Member verification
  - Coverage checking
- **SHA** (Social Health Authority)
  - Membership verification
  - Coverage tier information
- **Private Insurance** support
- Insurance claim management

### 🤖 AI-Powered Features
- **Symptom Checker**
  - AI-powered preliminary health assessment
  - Condition likelihood analysis
  - Emergency care recommendations
- **Treatment Suggestions**
  - AI-assisted treatment recommendations
  - Medication suggestions
  - Follow-up advice
- **Health Education**
  - AI-generated health information
  - Disease prevention tips
  - General care guidelines

## 🚀 Technology Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **bcryptjs** for password hashing
- **Axios** for API calls
- **OpenAI API** for AI features
- **M-Pesa Daraja API** for payments

### Frontend
- **React** 18+
- **React Router** for navigation
- **Axios** for API communication
- Responsive design with custom CSS

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn
- M-Pesa Developer Account (for payment integration)
- OpenAI API Key (for AI features)

### Setup Instructions

1. **Clone the repository**
```bash
cd community-health-service
```

2. **Install Backend Dependencies**
```bash
npm install
```

3. **Install Frontend Dependencies**
```bash
cd client
npm install
cd ..
```

4. **Configure Environment Variables**
```bash
cp .env.example .env
```

Edit the `.env` file with your credentials:
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Connection
MONGODB_URI=mongodb://localhost:27017/community-health-service

# JWT Secret (generate a strong secret key)
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production

# M-Pesa Configuration (get from Safaricom Daraja)
MPESA_CONSUMER_KEY=your_mpesa_consumer_key
MPESA_CONSUMER_SECRET=your_mpesa_consumer_secret
MPESA_SHORTCODE=your_business_shortcode
MPESA_PASSKEY=your_mpesa_passkey
MPESA_CALLBACK_URL=https://yourdomain.com/api/payments/mpesa/callback
MPESA_ENVIRONMENT=sandbox

# NSSF Integration
NSSF_API_KEY=your_nssf_api_key
NSSF_API_URL=https://api.nssf.or.ke/v1

# SHA Integration
SHA_API_KEY=your_sha_api_key
SHA_API_URL=https://api.sha.go.ke/v1

# OpenAI API (get from OpenAI)
OPENAI_API_KEY=your_openai_api_key

# Frontend URL
CLIENT_URL=http://localhost:3000
```

5. **Start MongoDB**
```bash
# Make sure MongoDB is running
mongod
```

6. **Run the Application**

**Option 1: Run both backend and frontend separately**
```bash
# Terminal 1 - Backend
npm run dev

# Terminal 2 - Frontend
cd client
npm start
```

**Option 2: Run both concurrently (requires concurrently package)**
```bash
npm run dev:full
```

7. **Access the Application**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- API Health Check: http://localhost:5000/api/health

## 📱 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new healthcare worker
- `POST /api/auth/login` - Login healthcare worker
- `GET /api/auth/me` - Get current user info

### Patients
- `GET /api/patients` - Get all patients
- `POST /api/patients` - Register new patient
- `GET /api/patients/:id` - Get patient details
- `PUT /api/patients/:id` - Update patient information
- `POST /api/patients/:id/visits` - Add visit record
- `DELETE /api/patients/:id` - Delete patient

### Payments
- `POST /api/payments/mpesa/stk-push` - Initiate M-Pesa payment
- `POST /api/payments/mpesa/callback` - M-Pesa callback (Safaricom)
- `POST /api/payments/cash` - Record cash payment
- `GET /api/payments` - Get all payments
- `GET /api/payments/:id` - Get payment details

### Insurance
- `POST /api/insurance/verify-nssf` - Verify NSSF membership
- `POST /api/insurance/verify-sha` - Verify SHA coverage
- `POST /api/insurance/claim` - Submit insurance claim
- `GET /api/insurance/claim-status/:claimNumber` - Check claim status
- `GET /api/insurance/patient/:patientId` - Get patient insurance info

### AI Features
- `POST /api/ai/symptom-checker` - AI symptom analysis
- `POST /api/ai/treatment-suggestion` - AI treatment suggestions
- `POST /api/ai/health-education` - Get health education content

## 🔐 Security Features

- Password hashing with bcryptjs
- JWT token-based authentication
- Protected API routes with middleware
- Role-based access control
- Input validation with express-validator
- CORS configuration
- Environment variable protection

## 🎨 User Interface

### Healthcare Worker Portal
1. **Login/Register** - Secure authentication
2. **Dashboard** - Overview of patients and statistics
3. **Patient Management** - Register and manage patients
4. **Patient Details** - Comprehensive patient information
5. **Visit Records** - Track patient visits (Doctors/Nurses)
6. **Payment Processing** - Handle payments via multiple methods

### Features by Role
- **Community Workers**: Patient registration, basic management
- **Nurses**: All community worker features + visit recording
- **Doctors**: All features + treatment planning, patient deletion

## 🔧 M-Pesa Integration Setup

1. **Create Safaricom Developer Account**
   - Visit: https://developer.safaricom.co.ke/
   - Sign up and create a new app

2. **Get Your Credentials**
   - Consumer Key
   - Consumer Secret
   - Business Shortcode (Paybill/Till Number)
   - Passkey

3. **Configure Callback URL**
   - Use ngrok for local testing: `ngrok http 5000`
   - Set callback URL in .env: `MPESA_CALLBACK_URL`

4. **Test in Sandbox**
   - Use test credentials from Safaricom
   - Test phone numbers: 254708374149

## 🤖 AI Features Setup

1. **Get OpenAI API Key**
   - Visit: https://platform.openai.com/
   - Create account and get API key
   - Add to .env: `OPENAI_API_KEY`

2. **AI Features Available**
   - Symptom analysis based on patient data
   - Treatment recommendations
   - Health education content generation

## 📊 Database Schema

### User Schema
- name, email, password (hashed)
- role (doctor, nurse, community_worker)
- phoneNumber, licenseNumber, specialization
- isActive, createdAt

### Patient Schema
- Personal info (name, age, gender, contact)
- Medical info (sickness, symptoms, diagnosis)
- Insurance info (provider, number, status)
- visits[], payments[], medicalHistory[]
- assignedWorker reference

### Payment Schema
- patient reference
- amount, paymentMethod, status
- transactionId, mpesaReceiptNumber
- insuranceClaim (for insurance payments)

## 🚀 Deployment

### Backend Deployment (Heroku/Render)
```bash
# Set environment variables
# Deploy using Git or platform-specific method
```

### Frontend Deployment (Vercel/Netlify)
```bash
cd client
npm run build
# Deploy the build folder
```

### Database (MongoDB Atlas)
- Create MongoDB Atlas account
- Set up cluster
- Update MONGODB_URI in production environment

## 🔄 Future Enhancements

- [ ] SMS notifications for appointments
- [ ] WhatsApp integration for communication
- [ ] Inventory management for medicines
- [ ] Advanced analytics and reporting
- [ ] Mobile app (React Native)
- [ ] Telemedicine video consultations
- [ ] Prescription management
- [ ] Lab results integration
- [ ] Appointment scheduling
- [ ] Multi-language support

## 📝 License

MIT License - feel free to use this project for learning or commercial purposes.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues or questions, please open an issue in the repository.

---

**Made with ❤️ for Community Health Services**