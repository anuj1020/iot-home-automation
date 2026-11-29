# Nginx Quick Reference Guide

A beginner-friendly reference for managing your local web server with nginx.

## Table of Contents
- [Basic Commands](#basic-commands)
- [File Locations](#file-locations)
- [Adding a New Site](#adding-a-new-site)
- [Troubleshooting](#troubleshooting)
- [Folder Structure](#folder-structure)

---

## Basic Commands

These commands help you control the nginx web server. You'll need to use `sudo` (superuser do) for most of these commands.

### Starting, Stopping, and Restarting

| Command | What it does |
|---------|--------------|
| `sudo systemctl start nginx` | Starts the nginx server |
| `sudo systemctl stop nginx` | Stops the nginx server completely |
| `sudo systemctl restart nginx` | Stops and starts nginx again (use after config changes) |
| `sudo systemctl reload nginx` | Reloads configuration without stopping (gentler than restart) |

### Checking Server Status

```bash
sudo systemctl status nginx
```

This shows if nginx is running, its process ID, memory usage, and recent log entries.

**What to look for:**
- `● nginx.service - A high performance web server` - Title
- `Active: active (running)` - Server is running ✅
- `Active: inactive (dead)` - Server is stopped ❌
- `Active: failed` - Server crashed or failed to start ❌

### Testing Configuration

```bash
sudo nginx -t
```

This checks if your nginx configuration files have any syntax errors. Always run this before reloading or restarting nginx.

**Expected output:**
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

## File Locations

Understanding where nginx stores its files is crucial for management.

### Main Configuration Files

| File | Purpose | Description |
|------|---------|-------------|
| `/etc/nginx/nginx.conf` | Main config | The primary configuration file for nginx |
| `/etc/nginx/sites-available/` | Site configs | Store your site configurations here (they're not active yet) |
| `/etc/nginx/sites-enabled/` | Active sites | Symlinks to sites you want to activate |

### Common Commands for File Locations

```bash
# View main configuration
cat /etc/nginx/nginx.conf

# List all available sites
ls /etc/nginx/sites-available/

# List all active sites
ls /etc/nginx/sites-enabled/

# View current symlink configuration
ls -la /etc/nginx/sites-enabled/
```

### Log Files

Logs are essential for troubleshooting. nginx keeps different types of logs in `/var/log/nginx/`.

| Log File | Purpose |
|----------|---------|
| `/var/log/nginx/access.log` | Records all requests to your server |
| `/var/log/nginx/error.log` | Records all errors and warnings |

**Viewing logs:**
```bash
# View access log (use Ctrl+C to stop)
tail -f /var/log/nginx/access.log

# View error log (use Ctrl+C to stop)
tail -f /var/log/nginx/error.log

# Search for errors in the error log
grep "error" /var/log/nginx/error.log
```

**Understanding log entries:**
```
127.0.0.1 - - [01/Jan/2024:12:00:00 +0000] "GET / HTTP/1.1" 200 612 "-" "Mozilla/5.0"
```
- `127.0.0.1` - IP address of the requester
- `200` - HTTP status code (200 = success, 404 = not found, 500 = server error)
- `612` - Size of response in bytes
- `GET /` - The request method and path

---

## Adding a New Site

Follow these steps to add a new website to your nginx server.

### Step 1: Create Your Site Directory

```bash
sudo mkdir -p /var/www/your-site-name
```

Replace `your-site-name` with your actual site name (e.g., `my-portfolio`).

### Step 2: Create a Simple Index File

```bash
sudo nano /var/www/your-site-name/index.html
```

Add some basic HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Your Site</title>
</head>
<body>
    <h1>Welcome to Your Site!</h1>
    <p>This is my new nginx site.</p>
</body>
</html>
```

Save and exit (Ctrl+X, then Y, then Enter in nano).

### Step 3: Set Proper Permissions

```bash
sudo chown -R $USER:$USER /var/www/your-site-name
sudo chmod -R 755 /var/www/your-site-name
```

### Step 4: Create the Nginx Configuration

Create a new configuration file:

```bash
sudo nano /etc/nginx/sites-available/your-site-name
```

Add this configuration:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name your-site-name.local;
    
    root /var/www/your-site-name;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Important:** Change `server_name` and `root` to match your site.

### Step 5: Enable Your Site

Create a symlink from `sites-available` to `sites-enabled`:

```bash
sudo ln -s /etc/nginx/sites-available/your-site-name /etc/nginx/sites-enabled/
```

### Step 6: Test and Restart Nginx

```bash
# Test configuration
sudo nginx -t

# If successful, restart nginx
sudo systemctl restart nginx
```

### Step 7: Add to Hosts File (Optional for Local Testing)

To access your site via a custom domain name:

```bash
sudo nano /etc/hosts
```

Add this line:

```
127.0.0.1    your-site-name.local
```

Now you can access your site at `http://your-site-name.local`.

---

## Troubleshooting

### Checking if Server is Running

```bash
# Check if nginx process is running
ps aux | grep nginx

# Check service status
sudo systemctl status nginx

# Test if server responds (install curl first if needed: sudo apt install curl)
curl -I http://localhost:8080
```

### Common Error 1: Port Already in Use

**Error message:**
```
Job for nginx.service failed because the control process exited with error code.
```

**Check what's using the port:**
```bash
# Check what's listening on port 8080
sudo lsof -i :8080

# Or use netstat
sudo netstat -tulpn | grep :8080
```

**Solution:**
- Change the port in your nginx configuration to a different one
- Or stop the process using that port: `sudo kill -9 [PID]`

### Common Error 2: Permission Denied

**Error message:**
```
403 Forbidden
```

**Solution:**
```bash
# Check directory permissions
ls -la /var/www/your-site-name

# Fix permissions
sudo chown -R www-data:www-data /var/www/your-site-name
sudo chmod -R 755 /var/www/your-site-name
```

### Common Error 3: Config Syntax Error

**Error message:**
```
nginx: [emerg] unknown directive "something" in /etc/nginx/sites-available/site:line
```

**Solution:**
1. Run `sudo nginx -t` to find the exact error
2. Open the file with nano: `sudo nano /path/to/config`
3. Check the line number mentioned in the error
4. Look for missing semicolons, unmatched braces, or typos

### Common Error 4: Site Not Found

**Symptoms:**
-访问 `http://localhost:8080` shows nginx welcome page instead of your content
-访问 your custom domain shows "404 Not Found"

**Solution:**
1. Verify your site is enabled: `ls -la /etc/nginx/sites-enabled/`
2. Check that the symlink exists and points to the correct file
3. Reload nginx: `sudo systemctl reload nginx`

---

## Understanding the Folder Structure

```
/etc/nginx/
├── nginx.conf                 # Main configuration file
├── sites-available/           # Store all site configurations here
│   ├── default               # Default site configuration
│   └── your-site-name        # Your custom site configurations
├── sites-enabled/             # Active sites (symlinks to sites-available)
│   ├── default -> ../sites-available/default
│   └── your-site-name -> ../sites-available/your-site-name
├── conf.d/                    # Additional configuration fragments
│   └── *.conf               # Additional config files
└── modules-available/         # Available nginx modules
    └── *.conf

/var/log/nginx/                # Log files
├── access.log                # All requests to your server
└── error.log                 # All errors and warnings

/var/www/                      # Web content
    └── your-site-name/       # Your site's files
        ├── index.html        # Default page
        └── other-files.html  # Additional pages
```

### Directory Breakdown

| Directory | Purpose |
|-----------|---------|
| `/etc/nginx/` | Configuration directory (like a program's settings) |
| `/etc/nginx/sites-available/` | Store site configs (they exist but aren't active) |
| `/etc/nginx/sites-enabled/` | Active sites (symlinks to sites-available) |
| `/var/log/nginx/` | Log files for troubleshooting |
| `/var/www/` | Actual website files that users see |

### The Symlink Concept

The magic happens through **symlinks** (symbolic links). Think of them like shortcuts or aliases:

```
/etc/nginx/sites-enabled/your-site -> /etc/nginx/sites-available/your-site
```

This means:
- You store configs in `sites-available`
- You "enable" sites by creating a symlink in `sites-enabled`
- nginx only reads configs from `sites-enabled`
- To disable a site, just delete the symlink (don't delete the original config!)

**Example:**
```bash
# Create symlink (enable)
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/

# Delete symlink (disable)
sudo rm /etc/nginx/sites-enabled/mysite
```

---

## Quick Reference Card

Copy and print this quick reference!

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           NGINX QUICK REFERENCE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Start Server:    sudo systemctl start nginx                               │
│  Stop Server:     sudo systemctl stop nginx                                │
│  Restart:         sudo systemctl restart nginx                             │
│  Reload Config:   sudo systemctl reload nginx                              │
│  Check Status:    sudo systemctl status nginx                              │
│  Test Config:     sudo nginx -t                                            │
│                                                                             │
│  Main Config:     /etc/nginx/nginx.conf                                    │
│  Available Sites: /etc/nginx/sites-available/                              │
│  Enabled Sites:   /etc/nginx/sites-enabled/                                │
│  Logs:            /var/log/nginx/                                          │
│                                                                             │
│  Add New Site:                                                              │
│  1. Create config: /etc/nginx/sites-available/site-name                    │
│  2. Enable: sudo ln -s /etc/nginx/sites-available/site-name               │
│     /etc/nginx/sites-enabled/                                              │
│  3. Test: sudo nginx -t                                                    │
│  4. Restart: sudo systemctl restart nginx                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Next Steps

- [Tutorial.md](tutorial.md) - Learn the basics of web servers and how to build your portfolio
- [Security.md](security.md) - Understand security considerations for your local server

---

**Remember:** Always run `sudo nginx -t` before restarting nginx to catch configuration errors!