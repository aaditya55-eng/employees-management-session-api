# employees-management-session-api
const express = require('express');
const session = require('express-session');
const RedisStore = require('connect-redis').default;
const { createClient } = require('redis');

const app = express();
app.use(express.json());

// --- 1. Redis & Session Setup ---
const redisClient = createClient(); 
redisClient.connect().catch(console.error);

app.use(session({
    store: new RedisStore({ client: redisClient, prefix: "ems_sess:" }),
    secret: 'ems_secure_secret',
    resave: false,
    saveUninitialized: false,
    cookie: {
        httpOnly: true,
        maxAge: 1000 * 60 * 60 * 8 // 8-hour shift duration
    }
}));

// --- 2. Custom Middleware: Auth & Roles ---
// This prevents repetitive "if(req.session.user)" checks in every route
const protect = (req, res, next) => {
    if (!req.session.user) {
        return res.status(401).json({ message: "Unauthorized: Please log in" });
    }
    next();
};

const restrictTo = (role) => {
    return (req, res, next) => {
        if (req.session.user.role !== role) {
            return res.status(403).json({ message: "Forbidden: Higher clearance required" });
        }
        next();
    };
};

// --- 3. API Routes ---

// Login: Set user data and role in session
app.post('/api/login', (req, res) => {
    const { email, password } = req.body;
    
    // In a real app, verify against a DB like MongoDB or PostgreSQL
    // Mock user for demo:
    const user = { id: 'emp_101', name: 'John Doe', role: 'admin' }; 

    req.session.user = {
        id: user.id,
        name: user.name,
        role: user.role
    };

    res.json({ message: `Logged in as ${user.name}` });
});

// Get Employee Profile (Available to all logged-in users)
app.get('/api/me', protect, (req, res) => {
    res.json(req.session.user);
});

// Delete Employee (Admin Only)
app.delete('/api/employees/:id', protect, restrictTo('admin'), (req, res) => {
    res.json({ message: `Employee ${req.params.id} removed by Admin.` });
});

// Logout
app.post('/api/logout', (req, res) => {
    req.session.destroy();
    res.clearCookie('connect.sid');
    res.json({ message: "Logged out successfully" });
});

app.listen(3000, () => console.log('EMS API running on port 3000'));
