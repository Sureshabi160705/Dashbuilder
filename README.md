# Custom Dashboard Creator

A modern, interactive application that allows users to create and customize personalized dashboards with drag-and-drop widgets, user authentication, and real-time data visualization.

![Dashboard Creator](https://img.shields.io/badge/Node.js-Express-green) ![Database](https://img.shields.io/badge/Database-MongoDB-green) ![Authentication](https://img.shields.io/badge/Auth-JWT-blue)

## ✨ Features

- 🔐 **User Authentication** - Secure login/signup with JWT tokens and bcrypt password hashing
- 🎨 **Drag-and-Drop Interface** - Easily customize your dashboard by dragging widgets around
- 📊 **Data Visualization** - Built-in support for charts and widgets using Chart.js
- 💾 **Persistent Storage** - Save your dashboard preferences to MongoDB
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile devices
- ⚡ **Fast & Lightweight** - Built with Express.js and Vanilla JavaScript
- 🔄 **Real-Time Updates** - Dynamic widget management with RESTful API

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v4 or higher) - [Download](https://www.mongodb.com/try/download/community) or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free cloud hosting)
- **npm** (comes with Node.js)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/custom-dashboard-creator.git
   cd custom-dashboard-creator
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create a `.env` file** in the root directory with the following variables:
   ```bash
   PORT=3000
   MONGO_URI=mongodb://localhost:27017/dashboard
   JWT_SECRET=your_secret_key_here
   ```
   
   **For MongoDB Atlas (Cloud):**
   ```bash
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/dashboard?retryWrites=true&w=majority
   ```

4. **Start the server**
   ```bash
   npm start
   ```

5. **Open in browser**
   - Navigate to `http://localhost:3000`
   - You should see the login page

## 📖 How to Use

### 1. **Sign Up / Login**
   - Click "Sign Up" to create a new account
   - Enter your email and password
   - Use your credentials to log in

### 2. **Create Your Dashboard**
   - After logging in, you'll see your custom dashboard
   - Click the "Add Widget" button to add new widgets

### 3. **Customize Widgets**
   - **Drag widgets** to reposition them on your dashboard
   - **Resize widgets** by dragging the corner handles
   - **Remove widgets** using the delete button
   - Your changes are **automatically saved**

### 4. **Widget Types**
   - 📊 Chart Widget - Display data in various chart formats
   - 📝 Text Widget - Display custom text or notes
   - 📈 Metric Widget - Show key performance indicators

## 📁 Project Structure

```
custom-dashboard-creator/
├── css/                      # Stylesheets
│   ├── global.css           # Global styles
│   ├── layout.css           # Layout styles
│   ├── components.css       # Component styles
│   ├── variables.css        # CSS variables
│   └── widgets.css          # Widget styles
├── js/                       # JavaScript files
│   ├── main.js              # Main app logic
│   ├── store.js             # State management
│   ├── auth.js              # Authentication logic
│   ├── ui.js                # UI interactions
│   ├── widgets.js           # Widget components
│   └── drag-drop.js         # Drag-and-drop functionality
├── routes/                   # API Routes
│   ├── auth.js              # Authentication endpoints
│   └── api.js               # Dashboard data endpoints
├── models/                   # Database Models
│   ├── User.js              # User model
│   ├── DashboardWidget.js   # Widget model
│   └── Order.js             # Order model
├── middleware/               # Custom Middleware
│   └── authMiddleware.js    # JWT authentication
├── index.html               # Main dashboard page
├── login.html               # Login page
├── server.js                # Express server setup
├── package.json             # Project dependencies
└── README.md                # This file
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/signup` - Create a new user account
- `POST /api/auth/login` - Log in with email and password
- `POST /api/auth/logout` - Log out (clears token)

### Dashboard Data
- `GET /api/data/widgets` - Fetch all widgets for current user
- `POST /api/data/widgets` - Create a new widget
- `PUT /api/data/widgets/:id` - Update a widget
- `DELETE /api/data/widgets/:id` - Delete a widget

### Health Check
- `GET /health` - Check if server is running

## 🔧 Configuration

### Important Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | `3000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/dashboard` |
| `JWT_SECRET` | Secret key for JWT tokens | `your_secret_key` |

## 📦 Dependencies

- **Express.js** - Web framework
- **MongoDB & Mongoose** - Database and ODM
- **JWT (jsonwebtoken)** - Authentication tokens
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin requests
- **Chart.js** - Data visualization
- **Lucide Icons** - Icon library

## 🛠️ Development

### Start development server with auto-reload
```bash
npm start
```

### Check API health
```bash
curl http://localhost:3000/health
```

## 🔐 Security Features

- ✅ Password hashing with bcryptjs
- ✅ JWT token-based authentication
- ✅ Protected API routes with middleware
- ✅ CORS enabled for safe cross-origin requests
- ✅ Environment variables for sensitive data

## 🐛 Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running locally or use MongoDB Atlas
- Check your `MONGO_URI` in `.env` file
- Verify network access on MongoDB Atlas

### Port Already in Use
- Change the `PORT` in your `.env` file
- Or kill the process using port 3000

### Authentication Issues
- Clear browser cookies and try again
- Check that `JWT_SECRET` is set in `.env`
- Verify token is being sent in request headers

## 📚 Learning Resources

- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [JWT Authentication](https://jwt.io/)
- [Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 💬 Support

If you encounter any issues or have questions:
- Open an issue on GitHub
- Check existing issues for solutions
- Review the troubleshooting section above

---

**Made with ❤️ for Dashboard Customization**

*Last Updated: April 2026*
