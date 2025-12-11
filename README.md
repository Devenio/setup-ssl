# SSL Certificate Setup Script

> **Automated SSL/TLS certificate management with Let's Encrypt and Docker**  
> Get free SSL certificates for your domain in minutes. Supports single domain and wildcard certificates with automatic renewal.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Shell Script](https://img.shields.io/badge/Shell-Bash-blue.svg)](https://www.gnu.org/software/bash/)
[![Docker](https://img.shields.io/badge/Docker-Required-blue.svg)](https://www.docker.com/)
[![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-Certbot-green.svg)](https://letsencrypt.org/)

A simple, automated bash script to obtain and manage **free SSL certificates** from **Let's Encrypt** using **Docker** and **Certbot**. Perfect for developers, DevOps engineers, and system administrators who need quick SSL/TLS setup without manual configuration. This script automates the entire process of obtaining, renewing, and managing SSL certificates for your web servers.

**Keywords**: Let's Encrypt SSL certificate, Docker SSL setup, automated certificate renewal, wildcard SSL certificate, free SSL certificate, Certbot Docker, HTTPS setup script, SSL automation, TLS certificate management

## Why Use This Script?

- 🚀 **Quick Setup**: Get SSL certificates in under 5 minutes
- 🔄 **Auto-Renewal**: Never worry about expired certificates
- 🐳 **Docker-Based**: No need to install Certbot locally
- 🌐 **Wildcard Support**: Secure all subdomains with one certificate
- 📝 **Well Documented**: Clear instructions for beginners
- 🔧 **Configurable**: Works with any domain and Docker setup
- 🆓 **100% Free**: Uses Let's Encrypt free SSL certificates
- 🔒 **Secure**: Proper file permissions and security best practices

## Features

- ✅ **Single domain certificates** (domain.com + www.domain.com)
- ✅ **Wildcard certificates** (*.domain.com) for all subdomains
- ✅ **Automatic certificate renewal** with built-in detection
- ✅ **Docker-based** (uses official Certbot image)
- ✅ **Docker Compose integration** for seamless workflow
- ✅ **Interactive prompts** for easy configuration
- ✅ **Environment variable support** for automation
- ✅ **HTTP and DNS challenge** methods supported
- ✅ **Proper security permissions** for certificate files

## Prerequisites

- Docker installed and running
- Docker Compose installed (or `docker compose` command available)
- Root or sudo access
- Domain name pointing to your server
- Port 80 accessible from the internet (for HTTP challenge)
- For wildcard certificates: DNS access to add TXT records

## Quick Start

Get your free SSL certificate in 4 simple steps:

1. **Clone or download the script:**
   ```bash
   git clone <your-repo-url>
   cd setup-ssl
   ```

2. **Make the script executable:**
   ```bash
   chmod +x setup-ssl.sh
   ```

3. **Run the script:**
   ```bash
   sudo ./setup-ssl.sh
   ```

4. **Follow the interactive prompts:**
   - Enter your domain name (e.g., `example.com`)
   - Enter your email address for Let's Encrypt notifications
   - Choose certificate type (single domain or wildcard)

That's it! Your SSL certificate will be ready to use in minutes.

## Configuration Options

You can configure the script using environment variables:

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SSL_DOMAIN` | Your domain name | Prompted if not set |
| `SSL_EMAIL` | Email for Let's Encrypt notifications | Prompted if not set |
| `SSL_DEPLOY_DIR` | Directory containing docker-compose.yml | Parent of script directory |
| `LETSENCRYPT_DIR` | Directory to store certificates | `$DEPLOY_DIR/letsencrypt` |
| `NGINX_SERVICE` | Docker Compose service name for web server | `nginx` |
| `DOCKER_NETWORK` | Docker network name (if needed) | Not set |

### Example with Environment Variables

```bash
export SSL_DOMAIN="example.com"
export SSL_EMAIL="admin@example.com"
export NGINX_SERVICE="web"
export DOCKER_NETWORK="my-network"
sudo ./setup-ssl.sh
```

## Certificate Types

This script supports two types of SSL certificates from Let's Encrypt:

### 1. Single Domain Certificate

Obtains a certificate for your domain and the `www` subdomain:
- `example.com`
- `www.example.com`

**Best for**: Simple websites, single applications, personal projects

**Requirements:**
- Port 80 must be accessible from the internet
- Your web server must be running and accessible
- The web server must be able to serve files from `/var/www/certbot` (or your configured webroot)

**Process:**
1. The script starts your web server (if not running)
2. Certbot performs HTTP challenge via port 80
3. Certificates are stored in `letsencrypt/conf/live/your-domain/`

### 2. Wildcard Certificate

Obtains a certificate for your domain and all subdomains:
- `example.com`
- `*.example.com` (covers api.example.com, app.example.com, etc.)

**Best for**: Multiple subdomains, microservices, complex applications

**Requirements:**
- DNS access to add TXT records
- Manual DNS challenge verification
- Ability to modify DNS records at your domain registrar

**Process:**
1. Certbot will prompt you to add a TXT record to your DNS
2. You add the record to your DNS provider (e.g., Cloudflare, Route53, GoDaddy)
3. Wait for DNS propagation (usually 1-5 minutes)
4. Press Enter to continue verification
5. Certificates are stored in `letsencrypt/conf/live/your-domain/`

## Certificate Renewal

The script automatically detects existing certificates and offers renewal:

```bash
sudo ./setup-ssl.sh
```

If certificates exist, you'll be prompted to renew them. The renewal process:
1. Renews all certificates
2. Restarts your web server automatically

### Manual Renewal

You can also renew certificates manually:

```bash
docker run --rm \
  -v /path/to/letsencrypt/conf:/etc/letsencrypt \
  -v /path/to/letsencrypt/www:/var/www/certbot \
  -v /path/to/letsencrypt/logs:/var/log/letsencrypt \
  certbot/certbot renew
```

## Directory Structure

After running the script, you'll have:

```
your-deploy-directory/
└── letsencrypt/
    ├── conf/
    │   └── live/
    │       └── your-domain/
    │           ├── fullchain.pem    # Full certificate chain
    │           ├── privkey.pem      # Private key
    │           └── chain.pem        # Certificate chain
    ├── www/                         # Webroot for HTTP challenge
    └── logs/                        # Certbot logs
```

## Using Certificates in Your Web Server

After obtaining your SSL certificate, you need to configure your web server to use it. Here are examples for common setups:

### Nginx Configuration

Update your Nginx configuration to use the SSL certificates:

```nginx
# HTTPS server block
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    # SSL certificate paths
    ssl_certificate /path/to/letsencrypt/conf/live/example.com/fullchain.pem;
    ssl_certificate_key /path/to/letsencrypt/conf/live/example.com/privkey.pem;

    # SSL configuration (recommended settings)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Your server configuration...
    location / {
        root /var/www/html;
        index index.html;
    }
}

# HTTP to HTTPS redirect
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}
```

### Docker Compose Volume Mount

Make sure to mount the certificates directory in your `docker-compose.yml`:

```yaml
services:
  nginx:
    image: nginx:latest
    volumes:
      - ./letsencrypt/conf:/etc/letsencrypt:ro
      - ./letsencrypt/www:/var/www/certbot:ro
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    ports:
      - "80:80"
      - "443:443"
    restart: unless-stopped
```

### Apache Configuration

If you're using Apache, configure it like this:

```apache
<VirtualHost *:443>
    ServerName example.com
    ServerAlias www.example.com

    SSLEngine on
    SSLCertificateFile /path/to/letsencrypt/conf/live/example.com/fullchain.pem
    SSLCertificateKeyFile /path/to/letsencrypt/conf/live/example.com/privkey.pem

    # Your server configuration...
</VirtualHost>

<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com
    Redirect permanent / https://example.com/
</VirtualHost>
```

## Troubleshooting

Common issues and their solutions:

### Error: "This script must be run as root or with sudo"
**Solution**: Run with `sudo ./setup-ssl.sh` or switch to root user

### Error: "Docker is not installed"
**Solution**: Install Docker following the official guide: https://docs.docker.com/get-docker/

### Error: "Docker Compose is not installed"
**Solution**: 
- Install Docker Compose: https://docs.docker.com/compose/install/
- Or use the newer `docker compose` command (included with Docker Desktop)

### Error: "Nginx failed to start"
**Solution**: 
- Check your `docker-compose.yml` and ensure the service name matches `NGINX_SERVICE` environment variable
- Check Docker logs: `docker compose logs nginx` or `docker-compose logs nginx`
- Verify your docker-compose.yml is valid: `docker compose config`

### Certificate renewal fails
**Solutions**:
- Ensure port 80 is accessible from the internet (check firewall rules)
- Check that your web server is running: `docker compose ps`
- Verify DNS records point to your server: `dig example.com`
- Check Let's Encrypt rate limits: https://letsencrypt.org/docs/rate-limits/

### Wildcard certificate DNS challenge fails
**Solutions**:
- Ensure the TXT record is added correctly to your DNS provider
- Wait a few minutes for DNS propagation (can take up to 48 hours, usually 5-15 minutes)
- Verify the record with: `dig -t TXT _acme-challenge.example.com`
- Make sure you're adding the record to the correct domain level
- Check for typos in the TXT record value

### Port 80 already in use
**Solution**: 
- Stop the service using port 80: `sudo lsof -i :80`
- Or configure your web server to use a different port and set up port forwarding

### Certificate files not found
**Solution**: 
- Verify the `LETSENCRYPT_DIR` path is correct
- Check that the certificate was successfully obtained: `ls -la $LETSENCRYPT_DIR/conf/live/your-domain/`
- Ensure you have read permissions on the certificate directory

## Automated Renewal

Let's Encrypt certificates expire after 90 days. Set up automatic renewal to never worry about expired certificates:

### Using Cron (Recommended)

Set up a cron job to automatically renew certificates:

```bash
# Edit crontab
sudo crontab -e

# Add this line (runs daily at 2 AM)
0 2 * * * /path/to/setup-ssl.sh

# Or renew certificates directly (faster, runs twice daily)
0 0,12 * * * docker run --rm -v /path/to/letsencrypt/conf:/etc/letsencrypt -v /path/to/letsencrypt/www:/var/www/certbot -v /path/to/letsencrypt/logs:/var/log/letsencrypt certbot/certbot renew --quiet && docker compose -f /path/to/docker-compose.yml restart nginx
```

### Using Systemd Timer

For more control, create a systemd service and timer:

**`/etc/systemd/system/certbot-renew.service`**:
```ini
[Unit]
Description=Renew Let's Encrypt certificates
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
ExecStart=/path/to/setup-ssl.sh
```

**`/etc/systemd/system/certbot-renew.timer`**:
```ini
[Unit]
Description=Renew Let's Encrypt certificates twice daily

[Timer]
OnCalendar=*-*-* 00,12:00:00
RandomizedDelaySec=3600
Persistent=true

[Install]
WantedBy=timers.target
```

Enable and start the timer:
```bash
sudo systemctl enable certbot-renew.timer
sudo systemctl start certbot-renew.timer
```

### Testing Renewal

Test your renewal setup:
```bash
# Dry run (won't actually renew)
docker run --rm -v /path/to/letsencrypt/conf:/etc/letsencrypt certbot/certbot renew --dry-run
```

## Security Notes

- ✅ Certificates are stored with proper permissions (600 for private key, 644 for certificates)
- ✅ The script requires root access to set permissions correctly
- ⚠️ **Private keys should never be committed to version control**
- ⚠️ Add `letsencrypt/` to your `.gitignore` file (already included in this repo)
- ✅ Let's Encrypt certificates are trusted by all major browsers
- ✅ Certificates are automatically renewed before expiration
- ✅ No sensitive data is stored in the script itself

## Use Cases

This script is perfect for:

- 🚀 **Docker-based applications** needing SSL certificates
- 🌐 **Web servers** (Nginx, Apache) running in containers
- 🏢 **Development and production environments**
- 📦 **Microservices** requiring multiple SSL certificates
- 🔒 **API servers** needing HTTPS encryption
- 🎯 **Personal projects** and small businesses
- 🏗️ **CI/CD pipelines** for automated certificate management

## Related Projects

- [Certbot](https://github.com/certbot/certbot) - The official Let's Encrypt client
- [Let's Encrypt](https://letsencrypt.org/) - Free, automated SSL/TLS certificates
- [Docker](https://www.docker.com/) - Container platform

## FAQ

**Q: Is this script free to use?**  
A: Yes! The script is open source and Let's Encrypt provides free SSL certificates.

**Q: Do I need to pay for SSL certificates?**  
A: No, Let's Encrypt provides free SSL certificates that are trusted by all major browsers.

**Q: How long are the certificates valid?**  
A: Let's Encrypt certificates are valid for 90 days. The script can automatically renew them.

**Q: Can I use this for production?**  
A: Yes! Let's Encrypt certificates are production-ready and trusted worldwide.

**Q: Does this work with Cloudflare?**  
A: Yes, but for wildcard certificates you'll need to use DNS challenge and add TXT records in Cloudflare.

**Q: What domains are supported?**  
A: Any domain that you control and can point to your server. The script works with any TLD.

## License

This script is provided as-is under the MIT License. Feel free to modify and use it for your projects.

## Contributing

Contributions are welcome! Please feel free to:
- 🐛 Report bugs by opening an issue
- 💡 Suggest new features
- 📝 Improve documentation
- 🔧 Submit pull requests

## Support

For issues, questions, or feature requests, please:
- 📖 Check the [Troubleshooting](#troubleshooting) section
- 🐛 Open an issue on GitHub
- 💬 Start a discussion

## Star History

If you find this script useful, please consider giving it a ⭐ on GitHub!

---

**Made with ❤️ for the open source community**

