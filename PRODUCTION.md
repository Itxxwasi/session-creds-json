# 🚀 Production Deployment Guide

This guide covers deploying WASI-MD Session Generator to production.

## Prerequisites

- Node.js >= 18.0.0
- npm >= 9.0.0
- Docker (optional, for containerized deployment)

## Environment Setup

1. Copy the example environment file:
```bash
cp .env.example .env
```

2. Configure your environment variables in `.env`:
```env
NODE_ENV=production
PORT=3001
CORS_ORIGIN=https://yourdomain.com
MAX_CONNECTIONS=5
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=20
LOG_LEVEL=info
```

## Deployment Options

### Option 1: Direct Node.js Deployment

1. Install dependencies:
```bash
npm ci --only=production
```

2. Start the server:
```bash
npm run prod
# or
NODE_ENV=production node server.js
```

3. Use a process manager like PM2:
```bash
pm2 start server.js --name wasi-md-generator --env production
pm2 save
pm2 startup
```

### Option 2: Docker Deployment

1. Build the Docker image:
```bash
docker build -t wasi-md-generator .
```

2. Run the container:
```bash
docker run -d \
  --name wasi-md-generator \
  -p 3001:3001 \
  -v $(pwd)/sessions:/app/sessions \
  --restart unless-stopped \
  -e NODE_ENV=production \
  wasi-md-generator
```

### Option 3: Docker Compose (Recommended)

1. Start the application:
```bash
docker-compose up -d
```

2. View logs:
```bash
docker-compose logs -f
```

3. Stop the application:
```bash
docker-compose down
```

## Production Checklist

- [ ] Set NODE_ENV=production
- [ ] Configure CORS_ORIGIN properly
- [ ] Set up proper logging
- [ ] Configure rate limiting
- [ ] Set up SSL/HTTPS (use reverse proxy like Nginx)
- [ ] Configure firewall rules
- [ ] Set up automated backups
- [ ] Configure monitoring and alerts
- [ ] Set up log rotation
- [ ] Enable compression
- [ ] Configure session cleanup

## Reverse Proxy Setup (Nginx)

Example Nginx configuration:

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket support
    location /socket.io/ {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## Security Best Practices

1. **Use HTTPS**: Always use SSL/TLS in production
2. **Firewall**: Only expose necessary ports
3. **Rate Limiting**: Already configured, adjust as needed
4. **Input Validation**: Validate all user inputs
5. **Session Cleanup**: Old sessions are automatically cleaned up
6. **Error Handling**: Don't expose sensitive error details
7. **Logging**: Use appropriate log levels
8. **Backups**: Regularly backup session data

## Monitoring

### Health Check Endpoint

The application provides a health check endpoint:

```bash
curl http://localhost:3001/health
```

Response:
```json
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "environment": "production"
}
```

### Logging

Logs are structured and can be integrated with:
- ELK Stack
- Splunk
- CloudWatch
- Papertrail

### Metrics to Monitor

- Active connections
- Session generation rate
- Error rate
- Response time
- Memory usage
- CPU usage

## Backup Strategy

1. Regular backups of `sessions/` directory
2. Store backups in secure, encrypted storage
3. Test restore procedures regularly
4. Keep multiple backup versions

## Troubleshooting

### Connection Issues

- Check firewall rules
- Verify port 3001 is accessible
- Check logs for errors

### Session Generation Fails

- Verify WhatsApp credentials
- Check rate limits
- Review error logs

### High Memory Usage

- Reduce MAX_CONNECTIONS
- Increase cleanup frequency
- Optimize session management

## Support

For issues or questions:
- Check logs: `docker-compose logs -f`
- Review configuration
- Contact MR WASI

---

**Made with ❤️ for WASI-MD**

