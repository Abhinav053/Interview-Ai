# Interview AI - AI-Powered Interview Preparation Platform

A full-stack web application that uses Google's Gemini AI to analyze job descriptions, resumes, and user profiles to generate personalized interview preparation reports, interview questions, skill gap analysis, and customized preparation plans.

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Architecture](#architecture)
4. [Project Structure](#project-structure)
5. [Features](#features)
6. [Setup and Installation](#setup-and-installation)
7. [Environment Configuration](#environment-configuration)
8. [API Endpoints](#api-endpoints)
9. [Database Models](#database-models)
10. [Frontend Components](#frontend-components)
11. [How It Works](#how-it-works)
12. [Key Technologies Explained](#key-technologies-explained)

---

## 🎯 Project Overview

**Interview AI** is an intelligent interview preparation assistant that leverages artificial intelligence to help job seekers prepare for technical interviews. The platform analyzes:

- **Job Descriptions**: The target job requirements and responsibilities
- **User Resumes**: Professional background and experience
- **Self-Description**: A brief overview of the candidate's background

Based on this analysis, the AI generates:

- **Match Score**: A percentage showing how well your profile matches the job (0-100)
- **Technical Questions**: Anticipated technical questions with answers and interview intentions
- **Behavioral Questions**: Expected behavioral questions with explanation
- **Skill Gaps**: Areas where you need improvement before the interview
- **Preparation Plan**: A day-by-day structured plan to prepare for the interview
- **Optimized Resume**: An AI-tailored resume adjusted for the specific job

---

## 💻 Tech Stack

### **Backend**

| Technology | Purpose |
|------------|---------|
| **Node.js + Express** | Server runtime and API framework |
| **MongoDB + Mongoose** | NoSQL database and ODM |
| **Google Generative AI (Gemini 3-Flash)** | AI model for generating interview insights |
| **JWT (jsonwebtoken)** | Authentication and authorization |
| **bcryptjs** | Password hashing and encryption |
| **Multer** | File upload handling and middleware |
| **PDF-Parse** | PDF parsing and text extraction |
| **Puppeteer** | HTML to PDF conversion |
| **Zod** | Schema validation and type checking |
| **Nodemon** | Development server auto-reload |

### **Frontend**

| Technology | Purpose |
|------------|---------|
| **React 19** | UI library and component framework |
| **React Router 7** | Client-side routing and navigation |
| **Axios** | HTTP client for API requests |
| **Sass/SCSS** | Styling and layout |
| **Vite** | Build tool and development server |
| **ESLint** | Code quality and linting |

---

## 🏗️ Architecture

The application follows a **three-tier architecture**:

```
┌─────────────────┐
│    Frontend     │ (React + Vite + Sass)
│   (Port 5173)   │
└────────┬────────┘
         │ HTTP/REST
         │
┌────────▼────────┐
│    Backend      │ (Node.js + Express)
│   (Port 3000)   │ • Controllers
└────────┬────────┘ • Services
         │          • Middlewares
         │          • Routes
┌────────▼────────┐
│    MongoDB      │ (NoSQL Database)
│    (Atlas)      │
└─────────────────┘
```

**External Services:**
- **Google Generative AI API**: For AI-powered interview analysis
- **Puppeteer**: For HTML to PDF rendering (headless browser)

---

## 📁 Project Structure

### **Backend Structure**

```
Backend/
├── package.json              # Project dependencies and scripts
├── server.js                 # Server entry point (runs on port 3000)
└── src/
    ├── app.js                # Express application configuration
    ├── config/
    │   └── database.js       # MongoDB connection setup
    ├── controllers/
    │   ├── auth.controller.js        # User registration, login, logout logic
    │   └── interview.controller.js   # Interview report generation logic
    ├── middlewares/
    │   ├── auth.middleware.js        # JWT verification and token validation
    │   └── file.middleware.js        # PDF file upload configuration (max 3MB)
    ├── models/
    │   ├── user.model.js             # User schema (username, email, password)
    │   ├── interviewReport.model.js  # Interview report schema with all AI-generated data
    │   └── blacklist.model.js        # Blacklisted JWT tokens for logout
    ├── routes/
    │   ├── auth.routes.js            # Authentication endpoints
    │   └── interview.routes.js       # Interview report endpoints
    └── services/
        └── ai.service.js             # AI service using Google Gemini API
```

### **Frontend Structure**

```
Frontend/
├── package.json              # Project dependencies
├── vite.config.js            # Vite build configuration
├── index.html                # HTML entry point
└── src/
    ├── main.jsx              # React entry point
    ├── App.jsx               # Root component with providers
    ├── app.routes.jsx        # Route configuration
    ├── style.scss            # Global styles
    ├── style/
    │   └── button.scss       # Button component styles
    └── features/
        ├── auth/             # Authentication feature module
        │   ├── auth.context.jsx           # Auth context provider
        │   ├── auth.form.scss             # Login/Register form styles
        │   ├── components/
        │   │   └── Protected.jsx          # Route protection wrapper
        │   ├── hooks/
        │   │   └── useAuth.js             # Custom hook for auth logic
        │   ├── pages/
        │   │   ├── Login.jsx              # Login page
        │   │   └── Register.jsx           # Register page
        │   └── services/
        │       └── auth.api.js            # Authentication API calls
        └── interview/        # Interview feature module
            ├── interview.context.jsx      # Interview context provider
            ├── hooks/
            │   └── useInterview.js        # Custom hook for interview logic
            ├── pages/
            │   ├── Home.jsx               # Interview report creation page
            │   └── Interview.jsx          # Report display page
            ├── services/
            │   └── interview.api.js       # Interview API calls
            └── style/
                ├── home.scss              # Home page styles
                └── interview.scss         # Interview report display styles
```

---

## ✨ Features

### **1. User Authentication**
- **Register**: Create new account with username, email, and password
- **Login**: Authenticate with email and password
- **Logout**: Secure logout with token blacklisting
- **Protected Routes**: Authentication-required pages secured with JWT
- **Password Security**: Passwords hashed using bcryptjs (10 salt rounds)

### **2. Interview Report Generation**
- **Multi-Source Input**: Accepts resume (PDF), job description, and self-description
- **Smart Matching**: AI analyzes compatibility between profile and job
- **Match Score**: 0-100 percentage showing profile-to-job fit
- **Match Score**: 0-100 percentage showing profile-to-job fit

### **3. AI-Generated Insights**

#### **Technical Questions** (Multiple)
- Specific technical questions likely to be asked
- Interviewer's intention behind each question
- Detailed answer guidance with approaches and key points

#### **Behavioral Questions** (Multiple)
- Behavioral interview questions based on job description
- Question intention and what interviewer is evaluating
- Sample answers and key talking points

#### **Skill Gap Analysis**
- Identifies missing skills needed for the role
- Severity rating for each gap (low, medium, high)
- Prioritized based on job requirements

#### **Preparation Plan**
- Day-by-day structured preparation schedule
- Daily focus areas (e.g., "Data Structures", "System Design")
- Specific tasks for each day (read articles, solve problems, watch videos)

### **4. Resume Optimization**
- **AI-Powered Resume**: Tailored to specific job description
- **PDF Export**: Generate download-ready resume
- **ATS-Friendly**: Optimized for Applicant Tracking Systems
- **Professional Design**: Clean, modern, single-page format

### **5. Report Management**
- **Save All Reports**: Interview reports stored in database
- **View History**: Access all previously generated reports
- **Detailed Reports**: View complete analysis with all sections
- **Report Sharing**: Access individual report details with unique IDs

---

## 🚀 Setup and Installation

### **Prerequisites**
- Node.js (v14 or higher)
- npm or yarn package manager
- MongoDB Account (MongoDB Atlas)
- Google Cloud Account with Generative AI API enabled
- Git

### **Step-by-Step Installation**

#### **1. Clone the Repository**
```bash
git clone <repository-url>
cd interview-ai-yt
```

#### **2. Backend Setup**

Navigate to the backend directory:
```bash
cd Backend
npm install
```

Install all dependencies including Express, MongoDB, JWT, AI services, etc.

#### **3. Frontend Setup**

Navigate to the frontend directory:
```bash
cd Frontend
npm install
```

Install React, routing, HTTP client, and build tools.

---

## 🔐 Environment Configuration

### **Backend Environment Variables (.env)**

Create a `.env` file in the `Backend` directory:

```env
# MongoDB Connection
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/database-name

# JWT Secret for Token Signing
JWT_SECRET=your-super-secret-jwt-key-here

# Google Generative AI API
GOOGLE_GENAI_API_KEY=your-google-genai-api-key-here

# Server Port (optional)
PORT=3000
```

**How to Get These Keys:**

1. **MongoDB URI**:
   - Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
   - Create a cluster and get the connection string
   - Replace username, password, and database name

2. **JWT Secret**:
   - Use any strong random string (or generate one at [randomkeygen.com](https://randomkeygen.com))
   - Example: `your-super-secret-key-2024!@#$`

3. **Google Generative AI Key**:
   - Go to [Google AI Studio](https://aistudio.google.com/app/apikeys)
   - Create a new API key
   - Enable the Generative AI API

### **Frontend Environment Variables (optional)**

Environment variables are typically not needed for frontend in Vite, but configuration can be added to `.env` if needed:

```env
VITE_API_URL=http://localhost:3000
```

---

## 🔌 API Endpoints

### **Authentication Endpoints** (`/api/auth`)

#### **1. Register User**
```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securePassword123!"
}

Response (201):
{
  "message": "User registered successfully",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

#### **2. Login User**
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securePassword123!"
}

Response (200):
{
  "message": "User loggedIn successfully.",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```
*Sets cookie: `token` containing JWT*

#### **3. Get Current User**
```http
GET /api/auth/get-me
Cookie: token=<jwt_token>

Response (200):
{
  "message": "User details fetched successfully",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

#### **4. Logout User**
```http
GET /api/auth/logout
Cookie: token=<jwt_token>

Response (200):
{
  "message": "User logged out successfully"
}
```
*Clears cookie and blacklists token*

---

### **Interview Report Endpoints** (`/api/interview`)

#### **1. Generate Interview Report** ⭐ Main Feature
```http
POST /api/interview/
Content-Type: multipart/form-data
Authorization: Bearer <jwt_token>

Form Data:
- resume: <PDF/DOCX file (max 3MB)>
- selfDescription: "10+ years as Senior Frontend Engineer at Google and Meta..."
- jobDescription: "We're hiring a Staff Engineer with React expertise..."

Response (201):
{
  "message": "Interview report generated successfully.",
  "interviewReport": {
    "_id": "507f1f77bcf86cd799439012",
    "title": "Senior Frontend Engineer",
    "matchScore": 87,
    "technicalQuestions": [
      {
        "question": "Explain how React hooks work and their lifecycle...",
        "intention": "Testing deep React knowledge",
        "answer": "Hooks are functions that let you use state and other React features..."
      },
      ...
    ],
    "behavioralQuestions": [
      {
        "question": "Tell us about a time you handled a difficult team member...",
        "intention": "Assessing emotional intelligence and teamwork",
        "answer": "In my previous role at Google, I encountered a senior engineer..."
      },
      ...
    ],
    "skillGaps": [
      {
        "skill": "GraphQL",
        "severity": "medium"
      },
      {
        "skill": "Kubernetes",
        "severity": "low"
      }
    ],
    "preparationPlan": [
      {
        "day": 1,
        "focus": "Review React fundamentals and hooks",
        "tasks": [
          "Read React documentation on hooks",
          "Practice building custom hooks",
          "Solve 3 LeetCode React problems"
        ]
      },
      ...
    ],
    "createdAt": "2024-03-31T10:30:00Z"
  }
}
```

#### **2. Get All Interview Reports**
```http
GET /api/interview/
Authorization: Bearer <jwt_token>

Response (200):
{
  "message": "Interview reports fetched successfully.",
  "interviewReports": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "title": "Senior Frontend Engineer",
      "matchScore": 87,
      "createdAt": "2024-03-31T10:30:00Z"
    },
    {
      "_id": "507f1f77bcf86cd799439013",
      "title": "Full Stack Developer",
      "matchScore": 72,
      "createdAt": "2024-03-30T14:20:00Z"
    }
  ]
}
```

#### **3. Get Specific Interview Report**
```http
GET /api/interview/report/:interviewId
Authorization: Bearer <jwt_token>

Response (200):
{
  "message": "Interview report fetched successfully.",
  "interviewReport": {
    // Full report with all details (same as generation response)
  }
}
```

#### **4. Generate Optimized Resume PDF**
```http
POST /api/interview/resume/pdf/:interviewReportId
Authorization: Bearer <jwt_token>

Response (200):
Content-Type: application/pdf
Content-Disposition: attachment; filename=resume_507f1f77bcf86cd799439012.pdf

[Binary PDF Data]
```

---

## 🗄️ Database Models

### **1. User Model**

```javascript
{
  username: {
    type: String,
    unique: true,
    required: true
  },
  email: {
    type: String,
    unique: true,
    required: true
  },
  password: {
    type: String,
    required: true  // Hashed with bcryptjs
  }
}
```

**Example Document:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "username": "john_doe",
  "email": "john@example.com",
  "password": "$2a$10$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36WQoeG6Lruj3..."
}
```

---

### **2. Interview Report Model**

```javascript
{
  jobDescription: String,          // Full job posting
  resume: String,                  // Extracted text from PDF
  selfDescription: String,         // User's background summary
  matchScore: Number (0-100),      // AI-calculated match percentage
  
  technicalQuestions: [{           // Array of technical questions
    question: String,
    intention: String,
    answer: String
  }],
  
  behavioralQuestions: [{          // Array of behavioral questions
    question: String,
    intention: String,
    answer: String
  }],
  
  skillGaps: [{                    // Areas to improve
    skill: String,
    severity: "low|medium|high"
  }],
  
  preparationPlan: [{              // Day-wise schedule
    day: Number,
    focus: String,
    tasks: [String]
  }],
  
  user: ObjectId,                  // Reference to User
  title: String,                   // Job title
  createdAt: DateTime,             // Timestamp
  updatedAt: DateTime
}
```

**Example Document:**
```json
{
  "_id": "507f1f77bcf86cd799439012",
  "jobDescription": "Senior Frontend Engineer - 5+ years React experience...",
  "resume": "John Doe\nEmail: john@example.com\nExperience: 10 years...",
  "selfDescription": "Experienced frontend engineer...",
  "matchScore": 87,
  "technicalQuestions": [
    {
      "question": "Explain React fiber architecture",
      "intention": "Assessing deep React knowledge",
      "answer": "React Fiber is an internal engine that manages rendering..."
    }
  ],
  "title": "Senior Frontend Engineer",
  "user": "507f1f77bcf86cd799439011",
  "createdAt": "2024-03-31T10:30:00Z"
}
```

---

### **3. Token Blacklist Model**

```javascript
{
  token: {
    type: String,
    required: true  // JWT token to invalidate
  },
  createdAt: DateTime,    // Automatic timestamp
  updatedAt: DateTime
}
```

**Purpose**: Stores logged-out tokens to prevent reuse. Tokens are checked during authentication.

---

## 🎨 Frontend Components

### **Authentication Flow Components**

#### **Protected Component**
- **Location**: `src/features/auth/components/Protected.jsx`
- **Purpose**: Route wrapper that checks if user is authenticated
- **Behavior**: Redirects to login if user is not authenticated

```jsx
<Protected>
  <Home />  {/* Only renders if authenticated */}
</Protected>
```

#### **Login Page**
- **Location**: `src/features/auth/pages/Login.jsx`
- **Features**:
  - Email and password input fields
  - Form validation
  - Error handling
  - Link to register page

#### **Register Page**
- **Location**: `src/features/auth/pages/Register.jsx`
- **Features**:
  - Username, email, password inputs
  - Password confirmation
  - Form submission with validation

### **Interview Flow Components**

#### **Home Page** (Interview Report Creation)
- **Location**: `src/features/interview/pages/Home.jsx`
- **Layout**: Two-panel design
  - **Left Panel**: Job description textarea
  - **Right Panel**: Resume upload + self-description
- **Features**:
  - PDF resume upload with drag-and-drop
  - Large textareas for descriptions
  - Real-time character counter
  - Generate report button
  - Loading state during AI processing

#### **Interview Page** (Report Display)
- **Location**: `src/features/interview/pages/Interview.jsx`
- **Logic**: Fetches and displays the generated report with:
  - Match score visualization
  - Technical questions section
  - Behavioral questions section
  - Skill gaps with severity indicators
  - Day-by-day preparation plan
  - Download resume PDF button

---

## 🧠 How It Works

### **Complete User Journey**

#### **Step 1: User Registration/Login**
```
1. User visits app → Redirected to /login
2. User registers with username, email, password
3. Backend hashes password with bcryptjs (10 rounds)
4. User stored in MongoDB
5. JWT token generated with user ID and username
6. Token set in cookie (1-day expiration)
7. User redirected to home page
```

#### **Step 2: Interview Report Creation**
```
1. User on Home page (/):
   - Pastes job description into left panel
   - Uploads resume (PDF/DOCX) or provides self-description
   
2. User clicks "Generate Report" button:
   - Resume file sent to backend
   - Text extracted from PDF using pdf-parse
   - Multipart form sent to: POST /api/interview/
   
3. Backend Processing:
   - Receives jobDescription, selfDescription, resume text
   - All data passed to AI service
   - Google Gemini API called with structured prompt
   - Zod schema validates AI response
   - Report data saved to MongoDB
   - Response returned with report ID
   
4. Frontend receives report:
   - User automatically redirected to /interview/:reportId
   - Report displayed with all AI-generated sections
```

#### **Step 3: Report Analysis**
```
AI Generates (via Gemini 3-Flash):

1. Match Score (0-100):
   - Analyzes alignment between resume and job
   - Considers experience, skills, education

2. Technical Questions (3-5):
   - Questions specific to job requirements
   - Each with interviewer intention
   - Each with detailed answer guidance

3. Behavioral Questions (2-4):
   - Based on job description and industry
   - Each with scoring rubric
   - Each with sample answer structure

4. Skill Gaps:
   - Missing technical skills
   - Missing soft skills
   - Severity rating (low/medium/high)
   - Prioritized by job importance

5. Preparation Plan:
   - 7-14 day schedule
   - Daily focus areas
   - Specific study tasks
   - Realistic and actionable

6. Resume PDF:
   - AI rewrites resume for specific job
   - Highlights relevant experience
   - ATS-optimized formatting
   - Tailored keywords from job description
```

#### **Step 4: Resume Download**
```
1. User clicks "Download Resume" on report page
2. Request sent to: POST /api/interview/resume/pdf/:reportId
3. Backend:
   - Fetches report from database
   - Calls Gemini AI to generate HTML resume
   - Puppeteer converts HTML to PDF
   - PDF buffer sent to frontend
4. Browser downloads PDF file
```

#### **Step 5: Logout**
```
1. User clicks logout
2. Request sent to: GET /api/auth/logout
3. Backend:
   - Extracts token from cookie
   - Adds token to blacklist collection
   - Clears cookie response
4. Frontend:
   - User redirected to /login
   - Auth context cleared
```

---

## 🔧 Key Technologies Explained

### **Google Generative AI (Gemini 3-Flash)**

The brain of the application. Uses structured output with Zod schemas for consistent responses.

**Why Gemini?**
- Free tier available
- Fast inference (flash model)
- Structured JSON output
- Excellent for analysis tasks

**How It's Used:**
1. **Generation**: Called with custom prompt + schema
2. **Validation**: Zod validates response structure
3. **Parsing**: JSON response parsed into database documents

**Example Prompt Flow:**
```
User Input:
- Resume: 5 years React developer...
- Job: Senior Frontend Engineer...
- Self: Experienced in TypeScript...

↓

Gemini Request with Schema:
- Expected output: JSON matching interviewReportSchema
- Model: gemini-3-flash-preview
- Response format: application/json

↓

Gemini Response (validated):
{
  "matchScore": 87,
  "technicalQuestions": [...],
  "behavioralQuestions": [...],
  ...
}
```

---

### **JWT Authentication Flow**

```
Login Process:
1. User POST /login with credentials
2. Password compared with hash using bcryptjs
3. If valid: JWT created with user ID
4. Token format: header.payload.signature
5. Token set in httpOnly cookie (more secure)
6. Every protected request includes token

Verification Process:
1. Protected route receives request
2. auth.middleware checks cookie for token
3. Token verified using JWT_SECRET
4. If blacklisted: rejected (logout security)
5. If valid: payload decoded, user added to request
6. Controller processes authenticated request

Logout Process:
1. User GET /logout
2. Token extracted and added to blacklist
3. Cookie cleared
4. Token becomes invalid for future requests
```

---

### **MongoDB Relationships**

```
User (1) ──→ (Many) InterviewReports
   │
   └─ _id: ObjectId
      username: String
      email: String
      password: String (hashed)

InterviewReport:
   │
   ├─ _id: ObjectId
   ├─ user: ObjectId (ref to User)
   ├─ title: String
   ├─ matchScore: Number
   ├─ resume: String
   ├─ technicalQuestions: Array
   ├─ behavioralQuestions: Array
   ├─ skillGaps: Array
   ├─ preparationPlan: Array
   └─ timestamps
```

---

### **File Upload Process (Multer + PDF Parser)**

```
User Selects PDF/DOCX
        ↓
Multer Middleware:
  - Stores in memory (not disk)
  - Max size: 3MB
  - Type: application/pdf, application/vnd.openxmlformats-officedocument.wordprocessingml.document
        ↓
PDF-Parse Library:
  - Converts binary to text
  - Extracts all text content
  - Handles formatting preservation
        ↓
Text sent to AI Service:
  - Combined with job description
  - Combined with self-description
  - Used for AI analysis
```

---

### **HTML to PDF Conversion (Puppeteer)**

```
AI Generated HTML:
<html>
  <head>Style...</head>
  <body>Resume content...</body>
</html>
        ↓
Puppeteer:
  1. Launches headless browser
  2. Sets HTML content
  3. Waits for network idle
  4. Takes PDF screenshot
  5. Sets margins: 20mm top/bottom, 15mm sides
  6. Closes browser
        ↓
PDF Buffer:
  - Returned to user
  - Downloaded as file
  - ATS-compatible format
```

---

## 🚀 Running the Application

### **Start Backend**
```bash
cd Backend
npm run dev
```
- Runs on `http://localhost:3000`
- Nodemon watches file changes for auto-reload

### **Start Frontend**
```bash
cd Frontend
npm run dev
```
- Runs on `http://localhost:5173`
- Vite dev server with HMR

### **Build for Production**

**Frontend:**
```bash
cd Frontend
npm run build
```
Creates optimized bundle in `dist/`

**Backend:**
- Directly use Node.js: `node server.js`
- Or containerize with Docker

---

## 📊 Data Flow Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                      USER BROWSER                            │
│                    (React Frontend)                          │
└─────────────┬──────────────────────────────────┬─────────────┘
              │                                  │
              │ 1. POST /register               │ 5. GET /api/interview
              │ 2. POST /login                  │ 6. POST /api/interview
              │ 3. GET /auth/get-me             │ 7. POST /resume/pdf
              │ 4. GET /auth/logout             │ 8. GET /report/:id
              │                                 │
┌─────────────▼─────────────────────────────────▼─────────────┐
│                   EXPRESS SERVER                             │
│                   (Port 3000)                                │
├──────────────────────────────────────────────────────────────┤
│  Routes │ Controllers │ Middlewares │ Services               │
│  ├─ Auth│ ├─ Register │ ├─ Auth     │ ├─ AI Service         │
│  │      │ ├─ Login    │ ├─ Upload   │ │  ├─ Generate Report │
│  └─ Int│ ├─ Logout   │ │           │ │  └─ Generate PDF    │
│         │ └─ GetMe    │ │           │ │                      │
│         │             │ │           │ └─ PDF Parser         │
│         │ Interview   │ │           │  └─ Resume Download   │
│         │ ├─ Generate │ │           │                        │
│         │ ├─ GetAll   │ │           │                        │
│         │ ├─ GetById  │ │           │                        │
│         │ └─ ResumePDF│ │           │                        │
└─────────┬─────────────┬─────────────┬───────────────────────┘
          │             │             │
          │             │             │ 3. Query/Create/Update
          │             │             │
┌─────────▼─────────────▼─────────────▼─────────────┐
│             MONGODB DATABASE                      │
│  Collections:                                      │
│  ├─ users (registered users)                      │
│  ├─ interviewReports (generated reports)          │
│  └─ blacklistTokens (invalidated JWTs)            │
└────────────────────────────────────────────────────┘
          │
          │ 4. External API Calls
          │
┌─────────▼────────────────────────────────────────┐
│  Google Generative AI (Gemini 3-Flash)           │
│  - Analyze resume vs job                          │
│  - Generate interview questions                   │
│  - Identify skill gaps                            │
│  - Create preparation plan                        │
│  - Optimize resume                                │
└──────────────────────────────────────────────────┘
```

---

## 🔒 Security Features

1. **Password Encryption**: bcryptjs with 10 salt rounds
2. **JWT Tokens**: Signed with secret, 1-day expiration
3. **Token Blacklist**: Logged-out tokens stored to prevent reuse
4. **CORS**: Restricted to localhost:5173
5. **Cookie Security**: HttpOnly not explicitly set (consider for production)
6. **File Validation**: Only PDF/DOCX, max 3MB
7. **Input Validation**: Zod schema validation on all inputs
8. **Protected Routes**: All interview endpoints require auth

---

## 🐛 Troubleshooting

### **Common Issues**

| Issue | Solution |
|-------|----------|
| "Cannot connect to MongoDB" | Check MONGO_URI in .env, ensure cluster is accessible |
| "Invalid API key" | Verify GOOGLE_GENAI_API_KEY is correct and API is enabled |
| "CORS error" | Ensure frontend runs on http://localhost:5173 |
| "Token invalid" | Clear cookies and login again |
| "CV upload fails" | Ensure PDF is < 3MB and properly formatted |

---

## 📝 License

ISC License

---

## 👨‍💻 Developer Notes

**Stack Highlights:**
- Full-stack JavaScript (Node + React)
- Modern async/await patterns throughout
- Structured AI output using Zod schemas
- Context API for state management
- Modular feature-based folder structure
- Server-side token validation

**Future Enhancements:**
- Mock interview feature with voice
- Interview history analytics
- Performance metrics tracking
- Resume parsing from LinkedIn
- Email notifications
- Multiple AI models support

---

**Last Updated**: March 31, 2026  
**Version**: 1.0.0

For issues or questions, please check the backend logs for API errors and browser console for frontend errors.
