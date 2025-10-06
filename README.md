# messenger<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Connect Messenger</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #0084ff;
            --primary-dark: #0066cc;
            --secondary: #f0f2f5;
            --text: #1c1e21;
            --text-light: #65676b;
            --white: #ffffff;
            --border: #e4e6eb;
            --success: #42b883;
            --error: #fa383e;
        }

        body {
            background-color: var(--secondary);
            color: var(--text);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            height: 90vh;
            background-color: var(--white);
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            display: flex;
            overflow: hidden;
        }

        /* Auth Screen Styles */
        .auth-container {
            width: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 40px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: var(--white);
        }

        .auth-form {
            width: 100%;
            max-width: 400px;
            background-color: var(--white);
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
            color: var(--text);
        }

        .auth-form h2 {
            margin-bottom: 20px;
            text-align: center;
            color: var(--primary);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.2s;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
        }

        .btn {
            display: inline-block;
            padding: 12px 20px;
            background-color: var(--primary);
            color: var(--white);
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.2s;
            text-align: center;
            width: 100%;
        }

        .btn:hover {
            background-color: var(--primary-dark);
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background-color: var(--primary);
            color: var(--white);
        }

        .auth-switch {
            text-align: center;
            margin-top: 20px;
            font-size: 14px;
        }

        .auth-switch a {
            color: var(--primary);
            text-decoration: none;
            font-weight: 600;
        }

        .logo {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .tagline {
            font-size: 1.2rem;
            margin-bottom: 30px;
            text-align: center;
            opacity: 0.9;
        }

        /* Main App Styles */
        .app-container {
            display: none;
            width: 100%;
            height: 100%;
        }

        .sidebar {
            width: 30%;
            background-color: var(--white);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .sidebar-header {
            padding: 20px;
            background-color: var(--white);
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .user-profile {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--primary);
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
            color: var(--white);
            font-size: 18px;
        }

        .user-info h3 {
            font-size: 16px;
            font-weight: 600;
        }

        .user-info p {
            font-size: 12px;
            color: var(--text-light);
        }

        .search-container {
            padding: 15px;
            border-bottom: 1px solid var(--border);
        }

        .search-box {
            width: 100%;
            padding: 10px 15px;
            border-radius: 20px;
            border: none;
            background-color: var(--secondary);
            font-size: 14px;
        }

        .nav-tabs {
            display: flex;
            border-bottom: 1px solid var(--border);
        }

        .nav-tab {
            flex: 1;
            text-align: center;
            padding: 15px;
            cursor: pointer;
            font-weight: 500;
            transition: background-color 0.2s;
        }

        .nav-tab.active {
            color: var(--primary);
            border-bottom: 3px solid var(--primary);
        }

        .tab-content {
            flex: 1;
            overflow-y: auto;
        }

        .tab-pane {
            display: none;
            height: 100%;
        }

        .tab-pane.active {
            display: block;
        }

        .contacts-list, .friends-list, .add-friends-list {
            height: 100%;
            overflow-y: auto;
        }

        .contact, .friend, .add-friend {
            display: flex;
            align-items: center;
            padding: 15px;
            border-bottom: 1px solid var(--border);
            cursor: pointer;
            transition: background-color 0.2s;
        }

        .contact:hover, .friend:hover, .add-friend:hover {
            background-color: var(--secondary);
        }

        .contact.active {
            background-color: #e5efff;
        }

        .contact-avatar, .friend-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: var(--primary);
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
            color: var(--white);
            font-size: 18px;
            margin-right: 15px;
        }

        .contact-info, .friend-info {
            flex: 1;
        }

        .contact-name, .friend-name {
            font-weight: 600;
            margin-bottom: 5px;
        }

        .last-message, .friend-status {
            font-size: 0.85rem;
            color: var(--text-light);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .friend-actions {
            display: flex;
            gap: 10px;
        }

        .btn-icon {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: var(--secondary);
            color: var(--text);
            cursor: pointer;
            transition: background-color 0.2s;
        }

        .btn-icon:hover {
            background-color: var(--border);
        }

        .btn-success {
            background-color: var(--success);
            color: var(--white);
        }

        /* Chat Area Styles */
        .chat-area {
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        .chat-header {
            padding: 15px 20px;
            background-color: var(--white);
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
        }

        .chat-header-info {
            margin-left: 15px;
        }

        .chat-header-name {
            font-weight: 600;
            font-size: 1.1rem;
        }

        .chat-header-status {
            font-size: 0.8rem;
            color: var(--text-light);
        }

        .messages-container {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            background-color: var(--secondary);
            display: flex;
            flex-direction: column;
        }

        .message {
            max-width: 70%;
            padding: 12px 16px;
            margin-bottom: 10px;
            border-radius: 18px;
            position: relative;
            word-wrap: break-word;
        }

        .received {
            align-self: flex-start;
            background-color: var(--white);
            border-top-left-radius: 5px;
        }

        .sent {
            align-self: flex-end;
            background-color: var(--primary);
            color: var(--white);
            border-top-right-radius: 5px;
        }

        .message-time {
            font-size: 0.7rem;
            text-align: right;
            margin-top: 5px;
            opacity: 0.7;
        }

        .message-input-container {
            padding: 15px 20px;
            background-color: var(--white);
            display: flex;
            align-items: center;
            border-top: 1px solid var(--border);
        }

        .message-input {
            flex: 1;
            padding: 12px 20px;
            border-radius: 20px;
            border: none;
            background-color: var(--secondary);
            font-size: 1rem;
            outline: none;
        }

        .send-button {
            margin-left: 10px;
            background-color: var(--primary);
            color: var(--white);
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        .send-button:hover {
            background-color: var(--primary-dark);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .container {
                width: 100%;
                height: 100vh;
                border-radius: 0;
            }
            
            .sidebar {
                width: 100%;
            }
            
            .chat-area {
                display: none;
            }
            
            .app-container.active .sidebar {
                display: none;
            }
            
            .app-container.active .chat-area {
                display: flex;
                width: 100%;
            }
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            background-color: var(--success);
            color: var(--white);
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            z-index: 1000;
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Authentication Screen -->
        <div class="auth-container" id="auth-screen">
            <div class="logo">
                <i class="fas fa-comments"></i>
                <span>Connect</span>
            </div>
            <p class="tagline">Stay connected with friends and family</p>
            
            <div class="auth-form" id="login-form">
                <h2>Login to Your Account</h2>
                <div class="form-group">
                    <label for="login-email">Email</label>
                    <input type="email" id="login-email" class="form-control" placeholder="Enter your email">
                </div>
                <div class="form-group">
                    <label for="login-password">Password</label>
                    <input type="password" id="login-password" class="form-control" placeholder="Enter your password">
                </div>
                <button class="btn" id="login-btn">Login</button>
                <div class="auth-switch">
                    Don't have an account? <a href="#" id="show-register">Sign up</a>
                </div>
            </div>
            
            <div class="auth-form" id="register-form" style="display: none;">
                <h2>Create New Account</h2>
                <div class="form-group">
                    <label for="register-name">Full Name</label>
                    <input type="text" id="register-name" class="form-control" placeholder="Enter your full name">
                </div>
                <div class="form-group">
                    <label for="register-email">Email</label>
                    <input type="email" id="register-email" class="form-control" placeholder="Enter your email">
                </div>
                <div class="form-group">
                    <label for="register-password">Password</label>
                    <input type="password" id="register-password" class="form-control" placeholder="Create a password">
                </div>
                <div class="form-group">
                    <label for="register-confirm">Confirm Password</label>
                    <input type="password" id="register-confirm" class="form-control" placeholder="Confirm your password">
                </div>
                <button class="btn" id="register-btn">Create Account</button>
                <div class="auth-switch">
                    Already have an account? <a href="#" id="show-login">Login</a>
                </div>
            </div>
        </div>
        
        <!-- Main App -->
        <div class="app-container" id="app-screen">
            <!-- Sidebar -->
            <div class="sidebar">
                <div class="sidebar-header">
                    <div class="user-profile">
                        <div class="avatar" id="user-avatar">U</div>
                        <div class="user-info">
                            <h3 id="user-name">User</h3>
                            <p id="user-status">Online</p>
                        </div>
                    </div>
                    <div class="btn-icon" id="logout-btn">
                        <i class="fas fa-sign-out-alt"></i>
                    </div>
                </div>
                
                <div class="search-container">
                    <input type="text" class="search-box" placeholder="Search messages or friends">
                </div>
                
                <div class="nav-tabs">
                    <div class="nav-tab active" data-tab="chats">Chats</div>
                    <div class="nav-tab" data-tab="friends">Friends</div>
                    <div class="nav-tab" data-tab="add-friends">Add Friends</div>
                </div>
                
                <div class="tab-content">
                    <!-- Chats Tab -->
                    <div class="tab-pane active" id="chats-tab">
                        <div class="contacts-list" id="contacts-list">
                            <!-- Contacts will be populated by JavaScript -->
                        </div>
                    </div>
                    
                    <!-- Friends Tab -->
                    <div class="tab-pane" id="friends-tab">
                        <div class="friends-list" id="friends-list">
                            <!-- Friends will be populated by JavaScript -->
                        </div>
                    </div>
                    
                    <!-- Add Friends Tab -->
                    <div class="tab-pane" id="add-friends-tab">
                        <div class="add-friends-list" id="add-friends-list">
                            <!-- Add friends list will be populated by JavaScript -->
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Chat Area -->
            <div class="chat-area">
                <div class="chat-header">
                    <div class="contact-avatar" id="active-contact-avatar">JD</div>
                    <div class="chat-header-info">
                        <div class="chat-header-name" id="active-contact-name">Select a conversation</div>
                        <div class="chat-header-status" id="active-contact-status">Start chatting with your friends</div>
                    </div>
                </div>
                
                <div class="messages-container" id="messages-container">
                    <div style="text-align: center; color: var(--text-light); margin-top: 50%;">
                        <i class="fas fa-comments fa-3x" style="margin-bottom: 15px;"></i>
                        <p>Select a conversation to start messaging</p>
                    </div>
                </div>
                
                <div class="message-input-container">
                    <input type="text" class="message-input" placeholder="Type a message..." id="message-input" disabled>
                    <button class="send-button" id="send-button" disabled>
                        <i class="fas fa-paper-plane"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Notification -->
    <div class="notification" id="notification"></div>

    <script>
        // Application State
        const state = {
            currentUser: null,
            users: JSON.parse(localStorage.getItem('messengerUsers')) || [],
            friends: JSON.parse(localStorage.getItem('messengerFriends')) || {},
            messages: JSON.parse(localStorage.getItem('messengerMessages')) || {},
            activeContact: null
        };

        // DOM Elements
        const authScreen = document.getElementById('auth-screen');
        const appScreen = document.getElementById('app-screen');
        const loginForm = document.getElementById('login-form');
        const registerForm = document.getElementById('register-form');
        const showRegisterLink = document.getElementById('show-register');
        const showLoginLink = document.getElementById('show-login');
        const loginBtn = document.getElementById('login-btn');
        const registerBtn = document.getElementById('register-btn');
        const logoutBtn = document.getElementById('logout-btn');
        const contactsList = document.getElementById('contacts-list');
        const friendsList = document.getElementById('friends-list');
        const addFriendsList = document.getElementById('add-friends-list');
        const messagesContainer = document.getElementById('messages-container');
        const messageInput = document.getElementById('message-input');
        const sendButton = document.getElementById('send-button');
        const activeContactName = document.getElementById('active-contact-name');
        const activeContactStatus = document.getElementById('active-contact-status');
        const activeContactAvatar = document.getElementById('active-contact-avatar');
        const userAvatar = document.getElementById('user-avatar');
        const userName = document.getElementById('user-name');
        const userStatus = document.getElementById('user-status');
        const notification = document.getElementById('notification');
        const navTabs = document.querySelectorAll('.nav-tab');
        const tabPanes = document.querySelectorAll('.tab-pane');

        // Initialize the app
        function init() {
            // Check if user is already logged in
            const savedUser = localStorage.getItem('currentUser');
            if (savedUser) {
                state.currentUser = JSON.parse(savedUser);
                showApp();
            }

            setupEventListeners();
            generateSampleData();
        }

        // Generate sample data if none exists
        function generateSampleData() {
            if (state.users.length === 0) {
                const sampleUsers = [
                    { id: 1, name: 'John Doe', email: 'john@example.com', password: 'password', avatar: 'JD' },
                    { id: 2, name: 'Alice Smith', email: 'alice@example.com', password: 'password', avatar: 'AS' },
                    { id: 3, name: 'Bob Johnson', email: 'bob@example.com', password: 'password', avatar: 'BJ' },
                    { id: 4, name: 'Emily Davis', email: 'emily@example.com', password: 'password', avatar: 'ED' }
                ];
                
                state.users = sampleUsers;
                saveData();
            }
        }

        // Setup event listeners
        function setupEventListeners() {
            // Auth form toggling
            showRegisterLink.addEventListener('click', (e) => {
                e.preventDefault();
                loginForm.style.display = 'none';
                registerForm.style.display = 'block';
            });

            showLoginLink.addEventListener('click', (e) => {
                e.preventDefault();
                registerForm.style.display = 'none';
                loginForm.style.display = 'block';
            });

            // Login
            loginBtn.addEventListener('click', handleLogin);

            // Register
            registerBtn.addEventListener('click', handleRegister);

            // Logout
            logoutBtn.addEventListener('click', handleLogout);

            // Send message
            sendButton.addEventListener('click', sendMessage);
            messageInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    sendMessage();
                }
            });

            // Nav tabs
            navTabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    const tabId = tab.getAttribute('data-tab');
                    
                    // Update active tab
                    navTabs.forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    
                    // Show corresponding tab pane
                    tabPanes.forEach(pane => pane.classList.remove('active'));
                    document.getElementById(`${tabId}-tab`).classList.add('active');
                    
                    // Load appropriate data
                    if (tabId === 'friends') {
                        renderFriends();
                    } else if (tabId === 'add-friends') {
                        renderAddFriends();
                    }
                });
            });
        }

        // Handle user login
        function handleLogin() {
            const email = document.getElementById('login-email').value;
            const password = document.getElementById('login-password').value;

            if (!email || !password) {
                showNotification('Please fill in all fields', 'error');
                return;
            }

            const user = state.users.find(u => u.email === email && u.password === password);
            
            if (user) {
                state.currentUser = user;
                localStorage.setItem('currentUser', JSON.stringify(user));
                showApp();
                showNotification('Login successful!', 'success');
            } else {
                showNotification('Invalid email or password', 'error');
            }
        }

        // Handle user registration
        function handleRegister() {
            const name = document.getElementById('register-name').value;
            const email = document.getElementById('register-email').value;
            const password = document.getElementById('register-password').value;
            const confirmPassword = document.getElementById('register-confirm').value;

            if (!name || !email || !password || !confirmPassword) {
                showNotification('Please fill in all fields', 'error');
                return;
            }

            if (password !== confirmPassword) {
                showNotification('Passwords do not match', 'error');
                return;
            }

            if (state.users.find(u => u.email === email)) {
                showNotification('User with this email already exists', 'error');
                return;
            }

            const newUser = {
                id: Date.now(),
                name,
                email,
                password,
                avatar: name.split(' ').map(n => n[0]).join('').toUpperCase()
            };

            state.users.push(newUser);
            saveData();

            // Auto login after registration
            state.currentUser = newUser;
            localStorage.setItem('currentUser', JSON.stringify(newUser));
            showApp();
            showNotification('Account created successfully!', 'success');
        }

        // Handle user logout
        function handleLogout() {
            state.currentUser = null;
            localStorage.removeItem('currentUser');
            showAuth();
            showNotification('You have been logged out', 'success');
        }

        // Show auth screen
        function showAuth() {
            authScreen.style.display = 'flex';
            appScreen.style.display = 'none';
            
            // Clear forms
            document.getElementById('login-email').value = '';
            document.getElementById('login-password').value = '';
            document.getElementById('register-name').value = '';
            document.getElementById('register-email').value = '';
            document.getElementById('register-password').value = '';
            document.getElementById('register-confirm').value = '';
            
            // Show login form by default
            loginForm.style.display = 'block';
            registerForm.style.display = 'none';
        }

        // Show app screen
        function showApp() {
            authScreen.style.display = 'none';
            appScreen.style.display = 'flex';
            
            // Update user info
            userAvatar.textContent = state.currentUser.avatar;
            userName.textContent = state.currentUser.name;
            
            // Initialize friends list for user if not exists
            if (!state.friends[state.currentUser.id]) {
                state.friends[state.currentUser.id] = [];
            }
            
            // Initialize messages for user if not exists
            if (!state.messages[state.currentUser.id]) {
                state.messages[state.currentUser.id] = {};
            }
            
            renderContacts();
            renderFriends();
            renderAddFriends();
        }

        // Render contacts (friends with recent messages)
        function renderContacts() {
            contactsList.innerHTML = '';
            
            const userFriends = state.friends[state.currentUser.id] || [];
            
            if (userFriends.length === 0) {
                contactsList.innerHTML = '<div style="text-align: center; padding: 20px; color: var(--text-light);">No friends yet. Go to the Add Friends tab to find people.</div>';
                return;
            }
            
            userFriends.forEach(friendId => {
                const friend = state.users.find(u => u.id === friendId);
                if (!friend) return;
                
                const contactElement = document.createElement('div');
                contactElement.className = `contact ${state.activeContact === friendId ? 'active' : ''}`;
                contactElement.dataset.contactId = friendId;
                
                // Get last message
                const userMessages = state.messages[state.currentUser.id] || {};
                const conversation = userMessages[friendId] || [];
                const lastMessage = conversation.length > 0 ? conversation[conversation.length - 1] : null;
                
                contactElement.innerHTML = `
                    <div class="contact-avatar">${friend.avatar}</div>
                    <div class="contact-info">
                        <div class="contact-name">${friend.name}</div>
                        <div class="last-message">${lastMessage ? lastMessage.text : 'No messages yet'}</div>
                    </div>
                `;
                
                contactElement.addEventListener('click', () => {
                    // Update active contact
                    state.activeContact = friendId;
                    
                    // Re-render contacts to update active state
                    renderContacts();
                    
                    // Render messages
                    renderMessages(friendId);
                    
                    // Enable message input
                    messageInput.disabled = false;
                    sendButton.disabled = false;
                    
                    // For mobile view, switch to chat area
                    if (window.innerWidth <= 768) {
                        document.querySelector('.app-container').classList.add('active');
                    }
                });
                
                contactsList.appendChild(contactElement);
            });
        }

        // Render friends list
        function renderFriends() {
            friendsList.innerHTML = '';
            
            const userFriends = state.friends[state.currentUser.id] || [];
            
            if (userFriends.length === 0) {
                friendsList.innerHTML = '<div style="text-align: center; padding: 20px; color: var(--text-light);">No friends yet. Go to the Add Friends tab to find people.</div>';
                return;
            }
            
            userFriends.forEach(friendId => {
                const friend = state.users.find(u => u.id === friendId);
                if (!friend) return;
                
                const friendElement = document.createElement('div');
                friendElement.className = 'friend';
                
                friendElement.innerHTML = `
                    <div class="friend-avatar">${friend.avatar}</div>
                    <div class="friend-info">
                        <div class="friend-name">${friend.name}</div>
                        <div class="friend-status">Online</div>
                    </div>
                    <div class="friend-actions">
                        <div class="btn-icon" data-action="message" data-friend-id="${friendId}">
                            <i class="fas fa-comment"></i>
                        </div>
                        <div class="btn-icon" data-action="remove" data-friend-id="${friendId}">
                            <i class="fas fa-user-minus"></i>
                        </div>
                    </div>
                `;
                
                friendsList.appendChild(friendElement);
            });
            
            // Add event listeners to friend actions
            document.querySelectorAll('[data-action="message"]').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const friendId = parseInt(e.currentTarget.getAttribute('data-friend-id'));
                    
                    // Switch to chats tab
                    navTabs.forEach(t => t.classList.remove('active'));
                    document.querySelector('[data-tab="chats"]').classList.add('active');
                    
                    tabPanes.forEach(pane => pane.classList.remove('active'));
                    document.getElementById('chats-tab').classList.add('active');
                    
                    // Set as active contact
                    state.activeContact = friendId;
                    renderContacts();
                    renderMessages(friendId);
                    
                    // Enable message input
                    messageInput.disabled = false;
                    sendButton.disabled = false;
                });
            });
            
            document.querySelectorAll('[data-action="remove"]').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const friendId = parseInt(e.currentTarget.getAttribute('data-friend-id'));
                    
                    // Remove friend
                    state.friends[state.currentUser.id] = state.friends[state.currentUser.id].filter(id => id !== friendId);
                    saveData();
                    
                    // Re-render
                    renderFriends();
                    renderContacts();
                    renderAddFriends();
                    
                    showNotification('Friend removed', 'success');
                });
            });
        }

        // Render add friends list
        function renderAddFriends() {
            addFriendsList.innerHTML = '';
            
            // Get users who are not already friends
            const nonFriends = state.users.filter(user => 
                user.id !== state.currentUser.id && 
                !state.friends[state.currentUser.id]?.includes(user.id)
            );
            
            if (nonFriends.length === 0) {
                addFriendsList.innerHTML = '<div style="text-align: center; padding: 20px; color: var(--text-light);">No more users to add.</div>';
                return;
            }
            
            nonFriends.forEach(user => {
                const friendElement = document.createElement('div');
                friendElement.className = 'add-friend';
                
                friendElement.innerHTML = `
                    <div class="friend-avatar">${user.avatar}</div>
                    <div class="friend-info">
                        <div class="friend-name">${user.name}</div>
                        <div class="friend-status">Click to add as friend</div>
                    </div>
                    <div class="friend-actions">
                        <div class="btn-icon btn-success" data-action="add" data-user-id="${user.id}">
                            <i class="fas fa-user-plus"></i>
                        </div>
                    </div>
                `;
                
                addFriendsList.appendChild(friendElement);
            });
            
            // Add event listeners to add friend buttons
            document.querySelectorAll('[data-action="add"]').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const userId = parseInt(e.currentTarget.getAttribute('data-user-id'));
                    
                    // Add to friends list
                    if (!state.friends[state.currentUser.id]) {
                        state.friends[state.currentUser.id] = [];
                    }
                    
                    state.friends[state.currentUser.id].push(userId);
                    saveData();
                    
                    // Re-render
                    renderFriends();
                    renderContacts();
                    renderAddFriends();
                    
                    showNotification('Friend added successfully!', 'success');
                });
            });
        }

        // Render messages for a contact
        function renderMessages(contactId) {
            messagesContainer.innerHTML = '';
            
            const contact = state.users.find(u => u.id === contactId);
            if (!contact) return;
            
            // Update chat header
            activeContactName.textContent = contact.name;
            activeContactStatus.textContent = 'Online';
            activeContactAvatar.textContent = contact.avatar;
            
            const userMessages = state.messages[state.currentUser.id] || {};
            const conversation = userMessages[contactId] || [];
            
            if (conversation.length === 0) {
                messagesContainer.innerHTML = `
                    <div style="text-align: center; color: var(--text-light); margin-top: 50%;">
                        <i class="fas fa-comments fa-3x" style="margin-bottom: 15px;"></i>
                        <p>No messages yet. Start a conversation with ${contact.name}!</p>
                    </div>
                `;
                return;
            }
            
            conversation.forEach(message => {
                const messageElement = document.createElement('div');
                messageElement.className = `message ${message.senderId === state.currentUser.id ? 'sent' : 'received'}`;
                
                messageElement.innerHTML = `
                    <div class="message-text">${message.text}</div>
                    <div class="message-time">${message.time}</div>
                `;
                
                messagesContainer.appendChild(messageElement);
            });
            
            // Scroll to the bottom of the messages
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        // Send a new message
        function sendMessage() {
            const messageText = messageInput.value.trim();
            
            if (messageText === '' || !state.activeContact) return;
            
            // Create new message object
            const newMessage = {
                id: Date.now(),
                text: messageText,
                time: getCurrentTime(),
                senderId: state.currentUser.id
            };
            
            // Initialize messages structure if needed
            if (!state.messages[state.currentUser.id]) {
                state.messages[state.currentUser.id] = {};
            }
            
            if (!state.messages[state.currentUser.id][state.activeContact]) {
                state.messages[state.currentUser.id][state.activeContact] = [];
            }
            
            // Add to messages
            state.messages[state.currentUser.id][state.activeContact].push(newMessage);
            
            // Also add to the recipient's messages
            if (!state.messages[state.activeContact]) {
                state.messages[state.activeContact] = {};
            }
            
            if (!state.messages[state.activeContact][state.currentUser.id]) {
                state.messages[state.activeContact][state.currentUser.id] = [];
            }
            
            // For the recipient, mark as received
            const receivedMessage = {
                ...newMessage,
                senderId: state.currentUser.id
            };
            
            state.messages[state.activeContact][state.currentUser.id].push(receivedMessage);
            
            saveData();
            
            // Render the new message
            renderMessages(state.activeContact);
            
            // Clear input
            messageInput.value = '';
        }

        // Get current time in HH:MM AM/PM format
        function getCurrentTime() {
            const now = new Date();
            let hours = now.getHours();
            let minutes = now.getMinutes();
            const ampm = hours >= 12 ? 'PM' : 'AM';
            
            hours = hours % 12;
            hours = hours ? hours : 12; // the hour '0' should be '12'
            minutes = minutes < 10 ? '0' + minutes : minutes;
            
            return `${hours}:${minutes} ${ampm}`;
        }

        // Save data to localStorage
        function saveData() {
            localStorage.setItem('messengerUsers', JSON.stringify(state.users));
            localStorage.setItem('messengerFriends', JSON.stringify(state.friends));
            localStorage.setItem('messengerMessages', JSON.stringify(state.messages));
        }

        // Show notification
        function showNotification(message, type = 'success') {
            notification.textContent = message;
            notification.style.backgroundColor = type === 'success' ? 'var(--success)' : 'var(--error)';
            notification.style.display = 'block';
            
            setTimeout(() => {
                notification.style.display = 'none';
            }, 3000);
        }

        // Initialize the app when DOM is loaded
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
