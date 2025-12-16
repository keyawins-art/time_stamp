# ⏱️ Timestamp Logger - Remote Data Collection System

A Flask-based web application that receives and stores timestamps from remote Python clients. Perfect for monitoring and collecting time-stamped data from distant computers with permanent PostgreSQL storage.

## 🌟 Features

- **Real-time Web Interface**: Beautiful, auto-refreshing dashboard to view all timestamps
- **PostgreSQL Database**: Persistent storage that survives deployments and restarts
- **Remote Client Support**: Python script sends timestamps every 5 seconds
- **Automatic Retry**: Client handles connection failures gracefully
- **Device Tracking**: Identifies and tracks multiple remote devices
- **Cloud Deployment**: Ready for Render deployment with zero configuration

## 📋 Prerequisites

- Python 3.11+
- Git
- GitHub account
- Render account (free tier works)

## 🚀 Quick Start

### Local Testing

1. **Install server dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the Flask server**:
   ```bash
   python app.py
   ```

3. **Open your browser**:
   Navigate to `http://localhost:5000`

4. **Install client dependencies** (in a new terminal):
   ```bash
   pip install -r client_requirements.txt
   ```

5. **Run the client**:
   ```bash
   python client.py
   ```

You should see timestamps appearing in the web interface!

## ☁️ Render Deployment

### Step 1: Prepare Your Repository

1. **Initialize Git** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Push to GitHub**:
   ```bash
   git branch -M main
   git remote add origin https://github.com/yourusername/timestamp-logger.git
   git push -u origin main
   ```

### Step 2: Deploy to Render

1. **Go to [Render Dashboard](https://dashboard.render.com/)**

2. **Create PostgreSQL Database**:
   - Click "New +" → "PostgreSQL"
   - Name: `timestamp-db`
   - Database: `timestamps`
   - User: `timestamp_user`
   - Region: Choose closest to you
   - Plan: **Free**
   - Click "Create Database"
   - **Save the Internal Database URL** (you'll need it)

3. **Create Web Service**:
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Name: `timestamp-logger`
   - Environment: **Python**
   - Region: Same as database
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app`
   - Plan: **Free**

4. **Add Environment Variable**:
   - In the web service settings, go to "Environment"
   - Add environment variable:
     - Key: `DATABASE_URL`
     - Value: (Paste the Internal Database URL from your PostgreSQL database)
   - Click "Save Changes"

5. **Deploy**:
   - Render will automatically deploy your app
   - Wait for deployment to complete (2-3 minutes)
   - You'll receive a URL like: `https://timestamp-logger.onrender.com`

### Step 3: Configure Remote Client

1. **Update `client.py`** on your remote PC:
   ```python
   SERVER_URL = "https://timestamp-logger.onrender.com"  # Your Render URL
   ```

2. **Run the client**:
   ```bash
   pip install -r client_requirements.txt
   python client.py
   ```

3. **Verify**: Open your Render URL in a browser and watch timestamps appear!

## 🎯 Usage

### Server Endpoints

- `GET /` - Web interface dashboard
- `POST /api/timestamp` - Receive timestamp from client
- `GET /api/timestamps` - Retrieve all timestamps (JSON)

### Client Configuration

Edit `client.py` to customize:

```python
SERVER_URL = "https://your-app.onrender.com"  # Your server URL
INTERVAL_SECONDS = 5  # How often to send timestamps
DEVICE_ID = socket.gethostname()  # Device identifier
```

## 🔧 Troubleshooting

### Client Connection Issues

1. **Check server URL**: Ensure `SERVER_URL` in `client.py` is correct
2. **Firewall**: Ensure outbound HTTPS connections are allowed
3. **Server status**: Verify your Render service is running

### Database Issues

1. **Check DATABASE_URL**: Ensure environment variable is set in Render
2. **PostgreSQL status**: Verify database is active in Render dashboard
3. **Logs**: Check Render logs for database connection errors

### Free Tier Limitations

- Render free tier web services spin down after 15 minutes of inactivity
- First request after inactivity may take 30-60 seconds to wake up
- PostgreSQL free tier has 90-day expiration (can be extended)

## 📊 Database Persistence

✅ **With PostgreSQL (Production)**:
- Data persists through deployments
- Data survives server restarts
- Permanent storage

✅ **With SQLite (Local)**:
- Used automatically for local testing
- Data stored in `timestamps.db`

## 🛠️ Development

The app automatically detects the environment:
- **Render**: Uses PostgreSQL via `DATABASE_URL`
- **Local**: Uses SQLite (`timestamps.db`)

No configuration changes needed between environments!

## 📝 License

MIT License - feel free to use and modify!

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

Made with ❤️ for remote data collection
