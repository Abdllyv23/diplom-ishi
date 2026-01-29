# Retail Order Management System

A complete, production-ready full-stack web application for managing retail orders, customers, and products.

## 🎯 Project Overview

This is a professional-grade order management system built with modern technologies. It provides a comprehensive solution for retail businesses to manage their orders, customers, and inventory efficiently.

### ✨ Features

- **User Authentication**: Secure login and registration
- **Orders Management**: Create, read, update, delete, and filter orders
- **Customer Management**: Manage customer information and history
- **Product Inventory**: Manage products with stock tracking
- **Dashboard & Analytics**: Real-time statistics and insights
- **Multi-Language Support**: English, Russian, and Uzbek
- **Dark Mode**: System-aware theme switching
- **Responsive Design**: Works perfectly on mobile, tablet, and desktop
- **Real-time Notifications**: Toast notifications for all operations
- **Professional UI**: Modern, premium design with smooth animations

## 🚀 Technology Stack

### Frontend
- **React 18** - UI framework
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client
- **CSS3** - Modern styling with variables and animations

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication token

### Database
- **MongoDB** - Document database
- **Mongoose** - Schema validation and data modeling

## 📁 Project Structure

```
retail-order-management/
├── backend/                 # Express.js API server
│   ├── src/
│   │   ├── models/         # Database models
│   │   ├── controllers/    # Request handlers
│   │   ├── routes/         # API routes
│   │   ├── middleware/     # Express middleware
│   │   ├── config/         # Configuration files
│   │   ├── utils/          # Utility functions
│   │   └── index.js        # Server entry point
│   ├── .env                # Environment variables
│   ├── package.json
│   └── README.md
│
├── frontend/                # React application
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── context/        # Context providers
│   │   ├── services/       # API services
│   │   ├── i18n/           # Translation files
│   │   ├── styles/         # CSS styles
│   │   ├── utils/          # Helper functions
│   │   ├── App.js
│   │   ├── Router.js
│   │   └── index.js
│   ├── .env                # Environment variables
│   ├── package.json
│   └── README.md
│
└── README.md              # This file
```

## ⚙️ Installation & Setup

### Prerequisites

- **Node.js** v14+ and **npm** v6+
- **MongoDB** v4.4+ (local or cloud instance)
- **Git** for version control

### 1. Clone Repository

```bash
git clone <repository-url>
cd retail-order-management
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file with your configuration
# Update MONGODB_URI and JWT_SECRET in .env

# Start the server
npm run dev          # Development mode with auto-reload
# or
npm start            # Production mode
```

The backend will start on `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm start
```

The frontend will start on `http://localhost:3000`

## 🔧 Environment Configuration

### Backend (.env)

```
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/retail-order-management
JWT_SECRET=your-super-secret-jwt-key-change-in-production
FRONTEND_URL=http://localhost:3000
```

### Frontend (.env)

```
REACT_APP_API_URL=http://localhost:5000/api
```

## 📚 API Documentation

### Authentication Endpoints

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (requires token)

### Orders Endpoints

- `GET /api/orders` - Get all orders (with pagination)
- `GET /api/orders/stats` - Get order statistics
- `POST /api/orders` - Create new order
- `GET /api/orders/:id` - Get order by ID
- `PUT /api/orders/:id` - Update order
- `DELETE /api/orders/:id` - Delete order

### Customers Endpoints

- `GET /api/customers` - Get all customers
- `POST /api/customers` - Create new customer
- `GET /api/customers/:id` - Get customer by ID
- `PUT /api/customers/:id` - Update customer
- `DELETE /api/customers/:id` - Delete customer

### Products Endpoints

- `GET /api/products` - Get all products
- `POST /api/products` - Create new product
- `GET /api/products/:id` - Get product by ID
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

## 🎨 UI/UX Features

- **Modern Design**: Carefully crafted color palette with primary #6366f1 and secondary #8b5cf6
- **Responsive Layout**: Mobile-first approach with breakpoints for all screen sizes
- **Dark Mode**: Automatic theme detection with manual toggle option
- **Smooth Animations**: Subtle transitions and animations throughout the app
- **Accessibility**: Semantic HTML and keyboard-friendly navigation
- **Loading States**: Spinner animations during data fetching
- **Empty States**: Helpful messages when no data is available
- **Toast Notifications**: Real-time feedback for all operations

## 🌍 Multi-Language Support

The application supports three languages:

- **English (EN)** - English
- **Russian (RU)** - Русский
- **Uzbek (UZ)** - O'zbekcha

Users can switch languages from the sidebar. Language preference is stored in localStorage.

## 🔐 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcryptjs for secure password storage
- **Input Validation**: Server-side validation on all endpoints
- **CORS**: Cross-Origin Resource Sharing configuration
- **Protected Routes**: Frontend route protection with auth context
- **Token Refresh**: Automatic token management

## 📱 Responsive Design

The application is fully responsive and works on:

- **Desktop**: Full feature set with optimized layout
- **Tablet**: Adjusted sidebar and grid layouts
- **Mobile**: Touch-friendly buttons and collapsible navigation

Breakpoints:
- Mobile: < 480px
- Tablet: < 768px
- Desktop: ≥ 768px

## 🧪 Testing the Application

### Test User Account

For testing, you can create a new account or use test credentials:

```
Email: test@example.com
Password: password123
```

### Sample Data

The system includes the ability to create:
- Orders with multiple items
- Customer profiles with detailed information
- Product inventory with stock tracking
- Real-time statistics and analytics

## 📊 Database Schema

### Users Collection
```javascript
{
  name: String,
  email: String,
  password: String (hashed),
  role: String (admin, manager, staff),
  isActive: Boolean,
  phone: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Orders Collection
```javascript
{
  orderNumber: String,
  customer: ObjectId,
  items: [{
    product: ObjectId,
    quantity: Number,
    unitPrice: Number,
    totalPrice: Number
  }],
  subtotal: Number,
  tax: Number,
  totalAmount: Number,
  status: String (pending, confirmed, shipped, delivered, cancelled),
  paymentStatus: String (pending, completed, failed),
  notes: String,
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}
```

### Customers Collection
```javascript
{
  name: String,
  email: String,
  phone: String,
  address: {
    street: String,
    city: String,
    state: String,
    postalCode: String,
    country: String
  },
  totalOrders: Number,
  totalSpent: Number,
  status: String (active, inactive),
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}
```

### Products Collection
```javascript
{
  name: String,
  sku: String,
  description: String,
  price: Number,
  stock: Number,
  category: String,
  status: String (active, inactive),
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}
```

## 🚢 Deployment Guide

### Backend Deployment (Heroku)

1. Create a Heroku account and install Heroku CLI
2. Update environment variables
3. Deploy:
   ```bash
   heroku create your-app-name
   git push heroku main
   ```

### Frontend Deployment (Vercel/Netlify)

1. Build the application:
   ```bash
   npm run build
   ```
2. Deploy to Vercel or Netlify using their CLI or web interface

### Database Hosting

- **MongoDB Atlas**: Cloud MongoDB service
- **Self-hosted**: Docker containers or dedicated servers

## 🐛 Troubleshooting

### Backend Won't Start

- Check MongoDB connection: `mongod --version`
- Verify environment variables in `.env`
- Check port 5000 is not in use: `lsof -i :5000`

### Frontend Connection Issues

- Verify backend is running on port 5000
- Check `REACT_APP_API_URL` in `.env`
- Clear browser cache and restart dev server

### Authentication Issues

- Clear localStorage in browser
- Check JWT_SECRET matches between frontend and backend
- Verify token is being sent in Authorization header

## 📝 Code Quality Standards

- Clean, readable code with descriptive naming
- Separation of concerns (models, controllers, routes)
- Proper error handling with try-catch blocks
- Input validation on both frontend and backend
- No console.log in production code
- Consistent formatting and indentation

## 🔄 Development Workflow

1. **Feature Branch**: Create a feature branch for each task
2. **Development**: Make changes and test locally
3. **Testing**: Verify all functionality works as expected
4. **Code Review**: Check code quality and standards
5. **Merge**: Merge to main branch
6. **Deployment**: Deploy to production

## 📚 Additional Resources

- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [MongoDB Documentation](https://docs.mongodb.com)
- [JWT Introduction](https://jwt.io)
- [Mongoose Documentation](https://mongoosejs.com)

## 💡 Future Enhancements

- [ ] Add payment integration (Stripe, PayPal)
- [ ] Implement advanced analytics with charts
- [ ] Add bulk operations (import/export)
- [ ] Real-time updates with WebSocket
- [ ] Advanced search with Elasticsearch
- [ ] User roles and permissions
- [ ] Activity logging and audit trail
- [ ] Email notifications
- [ ] SMS notifications
- [ ] Mobile app (React Native)

## 📞 Support

For issues or questions:
1. Check the README files in backend/ and frontend/
2. Review the API documentation
3. Check error messages in console
4. Contact development team

## 📄 License

This project is provided for educational and commercial use.

## 👨‍💻 Development Team

Built with ❤️ as a production-ready solution for retail order management.

---

**Last Updated**: January 2026

**Version**: 1.0.0

**Status**: Production Ready ✅
# diplom-ishi
