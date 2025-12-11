# SSL Certificate Setup Script

A simple bash script to obtain and manage SSL certificates from Let's Encrypt using Docker. This script supports both single domain and wildcard certificates.

## Features

- ✅ Single domain certificates (domain.com + www.domain.com)
- ✅ Wildcard certificates (*.domain.com)
- ✅ Automatic certificate renewal
- ✅ Docker-based (uses official Certbot image)
- ✅ Works with Docker Compose setups
- ✅ Interactive prompts for easy configuration

## Prerequisites

- Docker installed and running
- Docker Compose installed (or `docker compose` command available)
- Root or sudo access
- Domain name pointing to your server
- Port 80 accessible from the internet (for HTTP challenge)
- For wildcard certificates: DNS access to add TXT records

## Quick Start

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
   - Enter your domain name
   - Enter your email address
   - Choose certificate type (single domain or wildcard)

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

### 1. Single Domain Certificate

Obtains a certificate for your domain and the `www` subdomain:
- `example.com`
- `www.example.com`

**Requirements:**
- Port 80 must be accessible from the internet
- Your web server must be running and accessible
- The web server must be able to serve files from `/var/www/certbot` (or your configured webroot)

**Process:**
1. The script starts your web server (if not running)
2. Certbot performs HTTP challenge
3. Certificates are stored in `letsencrypt/conf/live/your-domain/`

### 2. Wildcard Certificate

Obtains a certificate for your domain and all subdomains:
- `example.com`
- `*.example.com`

**Requirements:**
- DNS access to add TXT records
- Manual DNS challenge verification

**Process:**
1. Certbot will prompt you to add a TXT record to your DNS
2. You add the record to your DNS provider
3. Press Enter to continue verification
4. Certificates are stored in `letsencrypt/conf/live/your-domain/`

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

### Nginx Example

```nginx
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    ssl_certificate /path/to/letsencrypt/conf/live/example.com/fullchain.pem;
    ssl_certificate_key /path/to/letsencrypt/conf/live/example.com/privkey.pem;

    # Your server configuration...
}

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
    volumes:
      - ./letsencrypt/conf:/etc/letsencrypt:ro
      - ./letsencrypt/www:/var/www/certbot:ro
```

## Troubleshooting

### Error: "This script must be run as root or with sudo"
- Solution: Run with `sudo ./setup-ssl.sh`

### Error: "Docker is not installed"
- Solution: Install Docker: https://docs.docker.com/get-docker/

### Error: "Nginx failed to start"
- Solution: Check your docker-compose.yml and ensure the service name matches `NGINX_SERVICE`
- Check Docker logs: `docker compose logs nginx`

### Certificate renewal fails
- Ensure port 80 is accessible
- Check that your web server is running
- Verify DNS records are correct

### Wildcard certificate DNS challenge fails
- Ensure the TXT record is added correctly
- Wait a few minutes for DNS propagation
- Verify the record with: `dig -t TXT _acme-challenge.example.com`

## Automated Renewal

Set up a cron job to automatically renew certificates:

```bash
# Edit crontab
sudo crontab -e

# Add this line (runs daily at 2 AM)
0 2 * * * /path/to/setup-ssl.sh
```

Or use a systemd timer for more control.

## Security Notes

- Certificates are stored with proper permissions (600 for private key)
- The script requires root access to set permissions correctly
- Private keys should never be committed to version control
- Add `letsencrypt/` to your `.gitignore` file

## License

This script is provided as-is. Feel free to modify and use it for your projects.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues and questions, please open an issue on GitHub.

