# 🤖 Base64 Session Generator for WASI-MD

Generate WhatsApp session credentials for WASI-MD bot using a web interface. Production-ready with security, scalability, and monitoring built-in.

## ✨ Features

- 🖥️ Beautiful web-based QR code scanner
- 📱 Real-time WhatsApp connection
- 🔐 Automatic session ID generation
- 📦 Sends creds.json as downloadable file via WhatsApp
- 🎯 One-click session generation
- 🔒 Production-ready with security features
- 🐳 Docker support included
- 📊 Rate limiting & connection management
- 🧹 Automatic session cleanup
- 🚀 Easy deployment options

---

## 🚀 Quick Start

### Development

1. **Install Dependencies**
```bash
cd base64sessiongenerator
npm install
```

2. **Start Server**
```bash
npm run dev
# or
npm start
```

3. **Open Browser**
Navigate to: `http://localhost:3001`

### Production

See [PRODUCTION.md](PRODUCTION.md) for detailed production deployment guide.

**Using Docker (Recommended):**
```bash
docker-compose up -d
```

**Direct Node.js:**
```bash
cp .env.example .env
npm ci --only=production
npm run prod
```

---

## 📱 How to Use

1. **Open the webpage** - Beautiful welcome screen
2. **Click "Get QR Code"** - Generate QR code instantly
3. **Scan with WhatsApp** - Use WhatsApp mobile app to scan
4. **Wait for connection** - Server connects to WhatsApp
5. **Receive credentials** - Download creds.json file via WhatsApp
6. **Save to bot** - Place file in your bot's session folder

---

## 📁 Directory Structure

```
base64sessiongenerator/
├── server.js              # Main server (production-ready)
├── package.json           # Dependencies & scripts
├── .env.example          # Environment configuration template
├── .gitignore            # Git ignore rules
├── Dockerfile            # Docker configuration
├── docker-compose.yml    # Docker Compose setup
├── PRODUCTION.md         # Production deployment guide
├── public/
│   └── index.html        # Beautiful web interface
├── sessions/             # Generated sessions (auto-created)
└── README.md             # This file
```

---

## 🔧 Configuration

### Environment Variables

Create `.env` file (copy from `.env.example`):

```env
NODE_ENV=production          # Environment: development/production
PORT=3001                    # Server port
CORS_ORIGIN=*                # CORS allowed origins
MAX_CONNECTIONS=5            # Max connections per IP
RATE_LIMIT_WINDOW_MS=900000  # Rate limit window (15 min)
RATE_LIMIT_MAX=20           # Max requests per window
LOG_LEVEL=info              # Logging level
```

### Available Scripts

```bash
npm start      # Start server (default)
npm run dev    # Development mode
npm run prod   # Production mode
```

---

## 🐳 Docker Deployment

### Quick Start
```bash
docker-compose up -d
```

### Custom Build
```bash
docker build -t wasi-md-generator .
docker run -d -p 3001:3001 wasi-md-generator
```

See [PRODUCTION.md](PRODUCTION.md) for detailed Docker instructions.

---

## 📋 What You Get

After scanning QR code via WhatsApp:

1. **Session ID** - Unique identifier
2. **creds.json File** - Complete credentials as downloadable file
3. **Instructions** - Step-by-step guide

---

## 💡 Usage in Bot

Once you download creds.json:

1. Create `session` folder in your bot directory
2. Save the downloaded file as `session/creds.json`
3. Run your bot - it will connect automatically!

---

## 🔒 Security Features

- ✅ **Helmet.js** - Security headers
- ✅ **Rate Limiting** - Prevent abuse
- ✅ **Connection Limits** - Per-IP connection management
- ✅ **CORS** - Configurable cross-origin access
- ✅ **Input Validation** - Safe data handling
- ✅ **Session Cleanup** - Auto-delete old sessions
- ✅ **Error Handling** - Safe error responses
- ✅ **Logging** - Comprehensive logging system

---

## 🎯 Production Features

- ✅ **Health Check** - `/health` endpoint for monitoring
- ✅ **Graceful Shutdown** - Clean process termination
- ✅ **Docker Support** - Containerized deployment
- ✅ **Process Manager** - PM2 ready
- ✅ **Reverse Proxy** - Nginx examples included
- ✅ **Monitoring** - Structured logging
- ✅ **Auto-scaling** - Connection pool management
- ✅ **Backup Ready** - Session data persistence

---

## 📊 Monitoring

### Health Check
```bash
curl http://localhost:3001/health
```

### View Logs
```bash
# Docker
docker-compose logs -f

# Direct
pm2 logs wasi-md-generator
```

---

## 🔧 Advanced Configuration

### Nginx Reverse Proxy

See [PRODUCTION.md](PRODUCTION.md) for complete Nginx configuration.

### PM2 Process Manager

```bash
pm2 start server.js --name wasi-md-generator
pm2 save
pm2 startup
```

---

## 📞 Support & Documentation

- **Production Guide**: [PRODUCTION.md](PRODUCTION.md)
- **Issues**: Contact MR Wasi
- **Security**: All sessions are stored locally

---

## 🚀 Deployment Platforms

- ✅ **VPS/Dedicated Server** - Ubuntu, CentOS, Debian
- ✅ **Docker** - Docker, Docker Compose, Kubernetes
- ✅ **Cloud Platforms** - AWS, Google Cloud, Azure
- ✅ **Process Managers** - PM2, Systemd, Supervisor

---

**Made with ❤️ for WASI-MD by MR WASI**

