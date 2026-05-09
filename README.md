# PersonalDiary

A full-stack personal diary application built with MERN stack (MongoDB, Express.js, React, Node.js). Users can register, login, and create/manage their personal diary entries with mood tracking.

## 🚀 Features

- **User Authentication**: Secure registration and login with JWT tokens
- **Diary Management**: Create, read, update, and delete diary entries
- **Mood Tracking**: Add mood to each diary entry
- **Responsive Design**: Clean, modern UI with responsive layout
- **REST API**: Well-structured API endpoints
- **REST Client Integration**: Pre-configured test.http file for API testing

## 🛠 Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT authentication
- **cors** - Cross-origin resource sharing

### Frontend
- **React** - UI library
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **CSS3** - Styling

### Development Tools
- **REST Client** (VS Code extension) - API testing
- **npm** - Package management

## 📁 Project Structure

```
PersonalDiary/
├── backend/
│   ├── config/
│   │   └── db.js                 # Database connection
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic
│   │   └── diaryController.js    # Diary CRUD operations
│   ├── middleware/
│   │   └── authMiddleware.js     # JWT authentication middleware
│   ├── models/
│   │   ├── User.js              # User schema
│   │   └── Diary.js             # Diary schema
│   ├── routes/
│   │   ├── authRoutes.js        # Authentication routes
│   │   └── diaryRoutes.js       # Diary routes
│   ├── server.js                # Main server file
│   ├── package.json             # Backend dependencies
│   └── seed.js                  # Database seeding script
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── Navbar.js        # Navigation component
│   │   ├── pages/
│   │   │   ├── Login.js         # Login page
│   │   │   ├── Register.js      # Registration page
│   │   │   └── Dashboard.js     # Diary dashboard
│   │   ├── App.js               # Main React app
│   │   ├── App.css              # Main styles
│   │   └── index.js             # React entry point
│   ├── package.json             # Frontend dependencies
│   └── public/
├── test.http                    # REST Client API tests
└── README.md                    # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn
- VS Code with REST Client extension (optional, for API testing)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/aisyah-bit/PersonalDiary.git
   cd PersonalDiary
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   ```

3. **Frontend Setup**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Variables**

   Create a `.env` file in the backend directory:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/personaldiary
   JWT_SECRET=your_jwt_secret_key_here
   ```

### Running the Application

1. **Start MongoDB** (if running locally)

2. **Start Backend Server**
   ```bash
   cd backend
   npm start
   ```
   Server will run on http://localhost:5000

3. **Start Frontend**
   ```bash
   cd frontend
   npm start
   ```
   Frontend will run on http://localhost:3000

## 📡 API Endpoints

### Authentication Routes
```
POST /api/auth/register  - Register new user
POST /api/auth/login     - User login
```

### Diary Routes (Protected)
```
GET    /api/diaries       - Get all user diaries
GET    /api/diaries/:id   - Get specific diary
POST   /api/diaries       - Create new diary
PUT    /api/diaries/:id   - Update diary
DELETE /api/diaries/:id   - Delete diary
```

### Request/Response Examples

**Register User:**
```json
POST /api/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Create Diary:**
```json
POST /api/diaries
Authorization: Bearer <jwt_token>
{
  "title": "My First Day",
  "content": "Today was wonderful! I explored the city and met new friends.",
  "mood": "happy"
}
```

## 🧪 Testing with REST Client

The project includes a `test.http` file for easy API testing:

1. Install the **REST Client** extension in VS Code
2. Open `test.http` in VS Code
3. Click the "Send Request" links above each request
4. Or use keyboard shortcuts:
   - `Ctrl+Alt+R` - Send current request
   - `Ctrl+Alt+L` - Send all requests

The test file includes:
- User registration and login
- Diary CRUD operations
- JWT token management
- Pre-configured variables

## 🎨 Usage

1. **Registration**: Create a new account with name, email, and password
2. **Login**: Authenticate with email and password
3. **Dashboard**: Create new diary entries with title, content, and mood
4. **View Diaries**: Access all your diary entries (frontend expansion needed)
5. **Edit/Delete**: Modify or remove diary entries (frontend expansion needed)

## 🔧 Development

### Available Scripts

**Backend:**
```bash
npm start      # Start production server
npm run dev    # Start development server (if nodemon installed)
```

**Frontend:**
```bash
npm start      # Start development server
npm run build  # Build for production
npm test       # Run tests
```

### Database Seeding

To populate the database with sample data:
```bash
cd backend
node seed.js
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Future Enhancements

- [ ] View all diary entries in dashboard
- [ ] Edit and delete diary entries from UI
- [ ] Search and filter diaries
- [ ] Mood analytics and charts
- [ ] Dark mode theme
- [ ] Export diaries to PDF
- [ ] Password reset functionality
- [ ] Email notifications

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Author

**Aisyah** - [aisyah-bit](https://github.com/aisyah-bit)

## 🙏 Acknowledgments

- MERN stack documentation
- REST Client extension for VS Code
- Open source community
