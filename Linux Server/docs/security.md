# Nginx Security Guide for Beginners

A beginner-friendly guide to understanding and implementing security for your local web server.

## Table of Contents
- [Understanding Web Server Security](#understanding-web-server-security)
- [Default nginx Security](#default-nginx-security)
- [Local Development Risks](#local-development-risks)
- [Firewall Basics](#firewall-basics)
- [Basic Security Measures](#basic-security-measures)
- [Password Protection](#password-protection)
- [Best Practices](#best-practices)

---

## Understanding Web Server Security

### Why Security Matters

Even for local development, understanding security is important because:

1. **Skill Building**: Learn good habits early
2. **Local Exposure**: Your server might be accessible to others on your network
3. **Future Deployment**: What you learn now will protect your production servers
4. **Data Protection**: Protect your personal projects and data

### Security vs. Convenience Trade-off

Security often requires extra steps. Find the right balance for your use case:

| Scenario | Security Level | Example |
|----------|---------------|---------|
| Personal development | Basic | Firewall enabled, simple permissions |
| Shared network | Medium | Password protection, restricted access |
| Public exposure | High | SSL, authentication, regular updates |

---

## Default nginx Security

### What nginx Provides by Default

nginx comes with several security features enabled by default:

| Feature | Protection Provides | Notes |
|---------|---------------------|-------|
| **No server version in headers** | Hides nginx version number | Prevents version-specific attacks |
| **Proper file permissions** | Prevents unauthorized access | Default settings usually sufficient |
| **Request validation** | Rejects malformed requests | Basic but effective |
| **Error handling** | Prevents information leakage | Custom error pages |

### Checking Default Security

```bash
# Check nginx version (without exposing in headers)
nginx -v

# Check headers (version should not be visible)
curl -I http://localhost:8080
```

**Expected output (no version in headers):**
```
HTTP/1.1 200 OK
Server: nginx
Date: Thu, 01 Jan 2024 12:00:00 GMT
Content-Type: text/html
Content-Length: 612
```

Notice: `Server: nginx` (no version number)

### What nginx Doesn't Do by Default

| Missing Security | Risk | Solution |
|------------------|------|----------|
| No password protection | Anyone can access your site | Add authentication |
| No rate limiting | Possible brute force attacks | Configure rate limiting |
| No SSL/TLS | Data transmitted in plain text | Use HTTPS |
| No firewall | Network exposure | Enable UFW |

---

## Local Development Risks

### Understanding the Threats

Even on localhost, consider these risks:

#### 1. Network Exposure

If your computer is on a shared network (home, office, public WiFi), others might access your server.

**Risk Level:** Medium

**Detection:**
```bash
# Check what ports are open
sudo ss -tlnp | grep :8080

# Check firewall status
sudo ufw status
```

#### 2. Sensitive Data Exposure

Your local server might host sensitive information or development data.

**Risk Level:** Low to Medium

**Prevention:**
- Never store passwords or API keys in code
- Use environment variables
- Keep development and production separate

#### 3. Cross-Site Scripting (XSS)

If your site displays user input, it could be vulnerable to XSS attacks.

**Risk Level:** Low (local only)

**Prevention:**
- Sanitize all user input
- Use Content Security Policy (CSP)

#### 4. Directory Listing

If you don't have an index file, nginx might show all files in a directory.

**Risk Level:** Low to Medium

**Prevention:**
```nginx
location / {
    autoindex off;  # Disable directory listing
}
```

---

## Firewall Basics

### What is a Firewall?

A **firewall** is like a security guard at your door. It decides what traffic is allowed to reach your server.

### Understanding UFW (Uncomplicated Firewall)

UFW is Ubuntu's firewall management tool. It makes firewall configuration easy.

#### Basic UFW Commands

```bash
# Check firewall status
sudo ufw status

# Enable firewall
sudo ufw enable

# Disable firewall
sudo ufw disable

# Reset firewall (removes all rules)
sudo ufw reset
```

#### Allowing Traffic

```bash
# Allow nginx (ports 80 and 443)
sudo ufw allow 'Nginx Full'

# Allow specific port (8080 for your development server)
sudo ufw allow 8080

# Allow from specific IP only
sudo ufw allow from 127.0.0.1 to any port 8080

# Allow SSH (essential - don't block yourself!)
sudo ufw allow OpenSSH
```

#### Denying Traffic

```bash
# Deny all connections to port 8080
sudo ufw deny 8080

# Deny from specific IP
sudo ufw deny from 192.168.1.100
```

### Configuring UFW for Your Setup

#### Option 1: Only Local Access (Recommended for Development)

```bash
# Deny external access to port 8080
sudo ufw deny 8080

# Or explicitly allow only localhost
sudo ufw allow from 127.0.0.1 to any port 8080
```

#### Option 2: Allow Network Access (For Testing with Other Devices)

```bash
# Allow from your entire local network
sudo ufw allow from 192.168.1.0/24 to any port 8080
```

Replace `192.168.1.0/24` with your network's IP range.

#### Option 3: Full Protection (Production-like)

```bash
# Default deny all incoming
sudo ufw default deny incoming

# Allow established connections
sudo ufw default allow outgoing

# Allow SSH (essential!)
sudo ufw allow OpenSSH

# Allow nginx
sudo ufw allow 'Nginx Full'

# Allow your development port
sudo ufw allow 8080

# Enable firewall
sudo ufw enable
```

### Checking Your Firewall Rules

```bash
sudo ufw status verbose
```

**Example output:**
```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
8080/tcp                   ALLOW       Anywhere
Nginx Full                 ALLOW       Anywhere
8080/tcp (v6)              ALLOW       Anywhere
Nginx Full (v6)            ALLOW       Anywhere
```

---

## Basic Security Measures

### Measure 1: Disable Directory Listing

Edit your nginx configuration:

```bash
sudo nano /etc/nginx/sites-available/portfolio
```

Add this line:

```nginx
server {
    listen 8080;
    server_name localhost;
    root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
    index index.html;

    # Disable directory listing
    autoindex off;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Measure 2: Hide Server Version

Edit the main nginx configuration:

```bash
sudo nano /etc/nginx/nginx.conf
```

Add this line in the `http` block:

```nginx
http {
    # Hide nginx version
    server_tokens off;
    
    # ... rest of configuration
}
```

### Measure 3: Set Proper File Permissions

```bash
# Make sure your files are readable but not executable
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/*.html
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/css/*.css
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/js/*.js

# Ensure the directory is readable
chmod 755 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio
```

### Measure 4: Create Custom Error Pages

Create custom error pages to prevent information leakage:

```bash
sudo mkdir -p /var/www/error-pages
sudo nano /var/www/error-pages/404.html
```

Add this HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>404 - Page Not Found</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 50px;
            background-color: #f5f5f5;
        }
        .error-container {
            max-width: 600px;
            margin: 0 auto;
        }
        h1 {
            color: #333;
            font-size: 3em;
        }
        p {
            color: #666;
            font-size: 1.2em;
        }
        a {
            color: #007bff;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <div class="error-container">
        <h1>404</h1>
        <p>Oops! The page you're looking for doesn't exist.</p>
        <p><a href="/">Go back to Home</a></p>
    </div>
</body>
</html>
```

Add to your nginx config:

```nginx
server {
    listen 8080;
    server_name localhost;
    root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
    index index.html;

    # Custom error pages
    error_page 404 /404.html;
    location = /404.html {
        root /var/www/error-pages;
        internal;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Measure 5: Rate Limiting (Prevent Abuse)

Add rate limiting to prevent brute force attacks:

```nginx
http {
    # Define rate limit zone
    limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;

    server {
        listen 8080;
        server_name localhost;
        root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
        index index.html;

        # Apply rate limiting
        location / {
            limit_req zone=one burst=5;
            try_files $uri $uri/ =404;
        }
    }
}
```

---

## Password Protection

### Method 1: Basic Authentication with htpasswd

#### Step 1: Install Apache Utilities

```bash
sudo apt update
sudo apt install apache2-utils
```

#### Step 2: Create User Credentials

```bash
# Create a new password file with first user
sudo htpasswd -c /etc/nginx/.htpasswd username1

# Add additional users (omit -c for additional users)
sudo htpasswd /etc/nginx/.htpasswd username2
```

You'll be prompted to enter and confirm passwords for each user.

#### Step 3: Verify Created File

```bash
cat /etc/nginx/.htpasswd
```

**Expected output:**
```
username1:$apr1$randomhash$
username2:$apr1$anotherhash$
```

#### Step 4: Configure Nginx

Edit your nginx configuration:

```bash
sudo nano /etc/nginx/sites-available/portfolio
```

Add authentication:

```nginx
server {
    listen 8080;
    server_name localhost;
    root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
    index index.html;

    # Password protection
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

#### Step 5: Test and Restart

```bash
# Test configuration
sudo nginx -t

# Restart nginx
sudo systemctl restart nginx
```

Now when you visit `http://localhost:8080`, you'll see a login prompt.

### Method 2: Password Protection for Specific Paths

Protect only certain directories:

```nginx
server {
    listen 8080;
    server_name localhost;
    root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Password protect admin section
    location /admin/ {
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        try_files $uri $uri/ =404;
    }
}
```

### Method 3: Using Environment Variables (Advanced)

Create a script to generate passwords:

```bash
#!/bin/bash
# secure-passwords.sh

# Generate a random password
password=$(openssl rand -base64 12)

# Create user
sudo htpasswd -bc /etc/nginx/.htpasswd admin "$password"

echo "Admin password: $password"
echo "Store this securely!"
```

---

## Best Practices

### Daily Development Practices

#### 1. Regular Updates

```bash
# Update nginx
sudo apt update && sudo apt upgrade nginx

# Check for security updates
sudo apt list --upgradable
```

#### 2. Backup Configuration

```bash
# Backup before making changes
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
sudo cp /etc/nginx/sites-available/portfolio /etc/nginx/sites-available/portfolio.backup
```

#### 3. Test Before Restarting

```bash
# Always test configuration
sudo nginx -t

# Only restart if test passes
if [ $? -eq 0 ]; then
    sudo systemctl restart nginx
    echo "Nginx restarted successfully"
else
    echo "Configuration test failed. nginx not restarted."
fi
```

#### 4. Monitor Logs

```bash
# Watch error log
tail -f /var/log/nginx/error.log

# Search for errors
grep "error" /var/log/nginx/error.log

# Check for unauthorized access attempts
grep "401" /var/log/nginx/access.log
```

### Development Environment Security

#### 1. Use Different Ports

Don't use standard ports for development:

| Standard | Development |
|----------|-------------|
| 80 | 8080 |
| 443 | 8443 |
| 3000 | 3001 |

#### 2. Separate Environments

```bash
# Development config
nano /etc/nginx/sites-available/portfolio-dev

# Production config
nano /etc/nginx/sites-available/portfolio-prod
```

#### 3. Disable Unnecessary Modules

```bash
# List loaded modules
nginx -V

# Comment out unused modules in nginx.conf (if applicable)
```

### Network Security

#### 1. Localhost Only (Most Secure)

```bash
# Bind to localhost only
listen 127.0.0.1:8080;
```

#### 2. Network Firewall

```bash
# Allow only local network
sudo ufw allow from 192.168.1.0/24 to any port 8080

# Block all other traffic
sudo ufw deny 8080
```

#### 3. Port Knocking (Advanced)

For very sensitive projects, consider port knocking to hide your service.

### Security Checklist

Use this checklist to secure your nginx setup:

- [ ] Firewall enabled and configured
- [ ] Directory listing disabled (`autoindex off;`)
- [ ] Server version hidden (`server_tokens off;`)
- [ ] File permissions correct (644 for files, 755 for directories)
- [ ] Custom error pages configured
- [ ] Rate limiting enabled
- [ ] Password protection for sensitive areas
- [ ] Regular updates applied
- [ ] Configuration backed up
- [ ] Logs monitored regularly
- [ ] No sensitive data in files
- [ ] Development/production environments separated

---

## Emergency Procedures

### If You Suspect a Breach

1. **Stop the server immediately:**
   ```bash
   sudo systemctl stop nginx
   ```

2. **Check logs:**
   ```bash
   tail -n 100 /var/log/nginx/access.log
   tail -n 100 /var/log/nginx/error.log
   ```

3. **Review recent changes:**
   ```bash
   # Check recent file modifications
   find /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio -type f -mtime -1
   ```

4. **Reset passwords:**
   ```bash
   sudo htpasswd -D /etc/nginx/.htpasswd username
   sudo htpasswd -c /etc/nginx/.htpasswd username
   ```

5. **Review and fix:**
   - Check file permissions
   - Review configuration
   - Update software

### Common Security Issues and Fixes

#### Issue 1: Unauthorized Access

**Symptoms:**
- Unknown IP addresses in logs
- Unexpected files created

**Fix:**
```bash
# Block the IP
sudo ufw deny from [IP_ADDRESS]

# Review file permissions
chmod 644 /path/to/affected/files
```

#### Issue 2: Permission Errors

**Symptoms:**
- 403 Forbidden errors
- Files not accessible

**Fix:**
```bash
# Fix permissions
chmod 755 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/*
```

#### Issue 3: Configuration Mistakes

**Symptoms:**
- Server won't start
- Configuration test fails

**Fix:**
```bash
# Check configuration
sudo nginx -t

# Restore backup if needed
sudo cp /etc/nginx/nginx.conf.backup /etc/nginx/nginx.conf
sudo systemctl restart nginx
```

---

## Summary

### Quick Security Commands

```bash
# Check firewall status
sudo ufw status

# Enable firewall with basic rules
sudo ufw enable
sudo ufw allow OpenSSH
sudo ufw allow 8080

# Test nginx configuration
sudo nginx -t

# Restart nginx
sudo systemctl restart nginx

# View logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# Check file permissions
ls -la /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/
```

### Security Priority List

1. **Enable firewall** (most important)
2. **Disable directory listing** (easy win)
3. **Set proper file permissions** (basic but crucial)
4. **Hide server version** (good practice)
5. **Use password protection** for sensitive areas

---

## Next Steps

- [Guide.md](guide.md) - Reference for nginx commands
- [Tutorial.md](tutorial.md) - Step-by-step tutorial for beginners

### Recommended Reading

- [Nginx Official Documentation](https://nginx.org/en/docs/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Linux Security Best Practices](https://linuxhint.com/linux_security_best_practices/)

---

**Remember:** Security is an ongoing process, not a one-time task. Regularly review and update your security measures!