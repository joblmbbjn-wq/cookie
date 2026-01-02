# Ghost Solutions Simple Authentication System

A simple console-based login and registration system that requires a valid license key for registration and connects with Discord bot license management.

## How It Works

### For Users:
1. **Launch Ghost Solutions** - The application shows a console menu
2. **Choose Option:**
   - `1` - Login with existing account
   - `2` - Register new account (requires license key)
   - `3` - Exit
3. **Registration:** 
   - Enter valid license key (gets validated first)
   - Enter username, email, password (twice to confirm)
   - Account gets linked to the license
4. **Login:** Enter username and password
5. **Success:** Application starts with your authenticated account

### For Admins:
1. **Start the server:** Run `npm run server` in the discord-bot directory
2. **Create licenses:** Use Discord command `/license create @user 30d` 
3. **Users register:** Users use the license key to create their account
4. **Account linking:** License automatically links to the registered account

## Features

- **License-required registration** - Must have valid license to register
- **Console-based authentication** - Simple text interface
- **License validation** - Checks if license is valid, active, and not expired
- **Account linking** - Each license can only be used once for registration
- **Secure login** - Password validation and account verification
- **Discord integration** - Licenses created via Discord bot
- **Hardware binding** - Each account tied to hardware ID
- **Account management** - Suspend/activate accounts via Discord

## Registration Flow

1. **Get License** - Admin creates license via Discord: `/license create @user 30d`
2. **User Registers:**
   - Launch Ghost Solutions → Choose "Register"
   - Enter license key → System validates it
   - Enter username, email, password
   - Account created and linked to license
3. **Future Logins** - Just username/password needed

## Setup

### 1. Start the License Server:
```bash
cd discord-bot
npm run server
```

### 2. Create Licenses (Discord):
```
/license create @username 30d
```

### 3. Build and Run Ghost Solutions:
- Compile the C++ application
- Launch the executable
- Follow the console prompts

## Discord Commands

- `/license create @user 30d` - Create license for Discord user
- `/license check LICENSE-KEY` - Check license status
- `/license revoke LICENSE-KEY` - Revoke a license

## Database

The system automatically creates:
- **users** table - Stores user accounts (now includes license_key)
- **licenses** table - Stores license keys (existing)
- **tickets** table - Support tickets (existing)

## Security

- **License validation** - Must have valid, active, non-expired license
- **One license per account** - Each license can only be used once
- **Hardware ID binding** - Prevents account sharing
- **Account suspension** - System for moderation
- **Input validation** - On registration fields

## Files

### C++ Client:
- `src/Authentication/SimpleLoginRegister.hpp` - Main authentication system
- `src/main.cpp` - Updated to use simple authentication

### Server:
- `discord-bot/server.js` - API endpoints for auth and license validation
- `discord-bot/database.js` - Database operations with license linking
- `discord-bot/commands/license.js` - License management

## API Endpoints

- `POST /api/auth/register` - Register new user (requires license key)
- `POST /api/auth/login` - User login
- `GET /api/license/validate` - Validate license key
- `GET /api/auth/profile/:username` - Get user profile and licenses

## Error Messages

**Registration:**
- "Invalid or expired license key" - License not found/expired
- "License already used by another account" - License already registered
- "Username already exists" - Username taken
- "Email already exists" - Email already registered

**Login:**
- "Invalid credentials" - Wrong username/password
- "Account suspended" - Account deactivated by admin

## Troubleshooting

**"No response from server"** - Make sure `npm run server` is running on port 3000

**"Invalid license key"** - Contact admin for valid license or check if expired

**"License already used"** - Each license can only register one account

**"Registration failed"** - Username or email might already exist