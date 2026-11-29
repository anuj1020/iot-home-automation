# Nginx Beginner Tutorial

A step-by-step guide to understanding and using nginx for your local web server setup.

## Table of Contents
- [What is a Web Server?](#what-is-a-web-server)
- [How Web Servers Work](#how-web-servers-work)
- [Understanding Domains and Ports](#understanding-domains-and-ports)
- [Setting Up Your First Site](#setting-up-your-first-site)
- [Building Your Portfolio](#building-your-portfolio)
- [Testing and Debugging](#testing-and-debugging)
- [Common Beginner Mistakes](#common-beginner-mistakes)

---

## What is a Web Server?

Think of a web server like a **waiter in a restaurant**.

### The Restaurant Analogy

| Real World | Web Server Equivalent |
|------------|----------------------|
| Customer orders food | Browser requests a webpage |
| Waiter takes order | Web server receives request |
| Kitchen prepares food | Web server processes request |
| Waiter delivers food | Web server sends response |
| Customer eats | Browser displays webpage |

### What nginx Does

**nginx** (pronounced "engine-x") is software that acts as a web server. Its job is simple:

1. **Listen** for requests from browsers
2. **Process** those requests
3. **Send back** the appropriate content

When you type `http://localhost:8080` in your browser:
1. Browser sends request to nginx
2. nginx finds the right folder
3. nginx looks for `index.html`
4. nginx sends the HTML back to your browser
5. Your browser renders the page

### Why Use nginx?

- **Fast**: nginx is designed for performance
- **Reliable**: Stable and efficient
- **Flexible**: Can serve static files, proxy to other servers, handle SSL
- **Simple**: Easy to configure for basic use cases

---

## How Web Servers Work

### The Request-Response Cycle

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Browser   │ ───────▶│   Web       │ ───────▶│   File      │
│ (Chrome,    │ Request │   Server    │ Find    │   System    │
│ Firefox,    │         │ (nginx)     │ Content │   (Hard      │
│ Safari, etc)│         │               │         │   Drive)    │
└─────────────┘         └─────────────┘         └─────────────┘
      ▲                                                         │
      │                                                         │
      │ Response                                                ▼
      │                                               ┌─────────────┐
      │ ───────────────────────────────────────────── │   Browser   │
      │                                               │   Display   │
      │                                               │   Content   │
      └───────────────────────────────────────────────┘         │
                                                                │
                                                ┌─────────────┐
                                                │   You see   │
                                                │   the page  │
                                                └─────────────┘
```

### Step-by-Step Breakdown

1. **Request Sent**: Browser asks for a specific file
2. **Request Received**: nginx receives the request
3. **Path Translation**: nginx converts URL to file path
4. **File Lookup**: nginx checks if file exists
5. **Response Sent**: nginx sends file contents back
6. **Display**: Browser renders the content

### Understanding URLs

```
http://localhost:8080/index.html
│    │      │         │     │
│    │      │         │     └── File name
│    │      │         └───────── File extension
│    │      │
│    │      └─────────────────── Port number
│    │
│    └─────────────────────────── Server address (localhost = your computer)
│
└──────────────────────────────── Protocol (http = unencrypted, https = encrypted)
```

---

## Understanding Domains and Ports

### What is a Domain?

A **domain** is like a street address for your website.

| Domain | Real World Equivalent |
|--------|----------------------|
| `localhost` | Your house |
| `example.com` | A business address |
| `mysite.local` | A nickname for your site |

For local development, we use `localhost` which always points to your own computer.

### What is a Port?

A **port** is like an apartment number at your house. The same address can host multiple services.

| Port | Typical Use |
|------|-------------|
| 80 | Standard HTTP (web pages) |
| 443 | Standard HTTPS (secure web pages) |
| 8080 | Alternative HTTP (development) |
| 3000 | Node.js development |
| 5432 | PostgreSQL database |

### Why Use Different Ports?

Think of ports like different phone numbers for different purposes:
- Main office: `localhost:80` (standard web)
- Developer line: `localhost:8080` (your development server)
- Admin line: `localhost:8081` (admin panel)

### Your Current Setup

Your nginx configuration uses port **8080**:

```nginx
server {
    listen 8080;           # Listen on port 8080
    server_name localhost; # respond to requests for localhost
    root /path/to/portfolio; # where your files are
}
```

This means:
- Access your site at: `http://localhost:8080`
- Port 8080 is used because it doesn't require sudo privileges
- Standard port 80 requires admin permissions

---

## Setting Up Your First Site

### Step 1: Start the Nginx Server

First, make sure nginx is running:

```bash
sudo systemctl start nginx
```

### Step 2: Verify It's Working

Open your browser and go to: `http://localhost:8080`

You should see the nginx welcome page if everything is set up correctly.

**If you see the nginx welcome page**: Success! ✅
**If you see a connection error**: Check that nginx is running: `sudo systemctl status nginx`

### Step 3: Understand the Configuration

Let's look at your current configuration:

```nginx
server {
    listen 8080;               # Listen on port 8080
    server_name localhost;     # respond to requests for localhost
    root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio; # where your files are
    index index.html;         # default file to serve

    location / {
        try_files $uri $uri/ =404;  # try to find the file, return 404 if not found
    }
}
```

**What each line does:**

| Line | Explanation |
|------|-------------|
| `listen 8080;` | Listen for requests on port 8080 |
| `server_name localhost;` | Only respond to requests for localhost |
| `root /path/to/portfolio;` | Look in this folder for files |
| `index index.html;` | If someone visits the root, show index.html |
| `location /` | For all URLs starting with / |
| `try_files $uri $uri/ =404;` | Try to find the file, try as directory, return 404 if not found |

### Step 4: Create Your First HTML File

Now let's create a simple HTML file in your portfolio folder.

```bash
cd "/home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio"
nano index.html
```

Add this HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f5f5f5;
        }
        header {
            background-color: #333;
            color: white;
            padding: 20px;
            text-align: center;
        }
        main {
            background-color: white;
            padding: 20px;
            margin-top: 20px;
            border-radius: 5px;
        }
        h1 {
            color: #333;
        }
        p {
            line-height: 1.6;
            color: #666;
        }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to My Portfolio</h1>
    </header>
    <main>
        <h2>About Me</h2>
        <p>Hello! I'm learning how to use nginx to host my own website.</p>
        
        <h2>My Projects</h2>
        <ul>
            <li><strong>Project 1:</strong> First project description here</li>
            <li><strong>Project 2:</strong> Second project description here</li>
            <li><strong>Project 3:</strong> Third project description here</li>
        </ul>
        
        <h2>How to Contact Me</h2>
        <p>Email: your.email@example.com</p>
        <p>GitHub: github.com/yourusername</p>
    </main>
</body>
</html>
```

Save and exit (Ctrl+X, then Y, then Enter).

### Step 5: Refresh Your Browser

Now visit `http://localhost:8080` again. You should see your new HTML page!

If you still see the nginx welcome page:
1. Make sure you renamed or removed the default nginx configuration
2. Restart nginx: `sudo systemctl restart nginx`

---

## Building Your Portfolio

### Organizing Your Files

Create this folder structure:

```
/home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/
├── index.html           # Main page (home)
├── about.html           # About page
├── contact.html         # Contact page
├── css/
│   └── style.css        # Stylesheet
├── js/
│   └── script.js        # JavaScript
└── images/
    ├── photo1.jpg       # Your photo
    └── project1.png     # Project screenshots
```

### Adding CSS for Better Styling

Create a `css` folder and `style.css` file:

```bash
mkdir -p css
nano css/style.css
```

Add this CSS:

```css
/* Reset and base styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    color: #333;
    background-color: #f4f4f4;
}

/* Layout */
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Navigation */
nav {
    background: #35424a;
    color: white;
    padding: 15px 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav .logo {
    font-size: 1.5em;
    font-weight: bold;
}

nav ul {
    list-style: none;
    display: flex;
    gap: 20px;
}

nav a {
    color: white;
    text-decoration: none;
}

nav a:hover {
    text-decoration: underline;
}

/* Header */
header {
    background: #35424a;
    color: white;
    padding: 80px 20px;
    text-align: center;
}

header h1 {
    font-size: 3em;
    margin-bottom: 10px;
}

header p {
    font-size: 1.2em;
    color: #e0e0e0;
}

/* Main content */
main {
    padding: 40px 20px;
}

section {
    background: white;
    padding: 30px;
    margin-bottom: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

section h2 {
    color: #35424a;
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 2px solid #35424a;
}

/* Projects grid */
.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 30px;
}

.project-card {
    background: #f9f9f9;
    padding: 20px;
    border-radius: 8px;
    text-align: center;
}

.project-card h3 {
    color: #35424a;
    margin-bottom: 10px;
}

/* Contact form */
form {
    max-width: 600px;
    margin: 0 auto;
}

form div {
    margin-bottom: 20px;
}

form label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
}

form input, form textarea {
    width: 100%;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1em;
}

form button {
    background: #35424a;
    color: white;
    padding: 12px 30px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1em;
}

form button:hover {
    background: #455a64;
}

/* Footer */
footer {
    background: #35424a;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 40px;
}

/* Responsive design */
@media (max-width: 768px) {
    header h1 {
        font-size: 2em;
    }
    
    nav {
        flex-direction: column;
        gap: 10px;
    }
}
```

### Adding JavaScript

Create a `js` folder and `script.js` file:

```bash
mkdir -p js
nano js/script.js
```

Add this JavaScript:

```javascript
// Smooth scrolling for navigation links
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({
            behavior: 'smooth'
        });
    });
});

// Form submission handling
document.querySelector('form')?.addEventListener('submit', function(e) {
    e.preventDefault();
    alert('Thank you for your message! This is a demo form.');
    this.reset();
});

// Add active class to current section
window.addEventListener('scroll', function() {
    const sections = document.querySelectorAll('section');
    const scrollPos = window.scrollY || document.documentElement.scrollTop;
    
    sections.forEach(section => {
        const sectionTop = section.offsetTop;
        const sectionHeight = section.offsetHeight;
        
        if (scrollPos >= sectionTop - 100) {
            const id = section.getAttribute('id');
            document.querySelectorAll('nav a').forEach(a => {
                a.classList.remove('active');
                if (a.getAttribute('href') === '#' + id) {
                    a.classList.add('active');
                }
            });
        }
    });
});
```

### Linking Everything Together

Update your `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <nav>
        <div class="container">
            <div class="logo">MyPortfolio</div>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <header id="home">
        <div class="container">
            <h1>Welcome to My Portfolio</h1>
            <p>Web Developer | Designer | Creator</p>
        </div>
    </header>

    <main class="container">
        <section id="about">
            <h2>About Me</h2>
            <p>Hello! I'm passionate about creating digital experiences. I'm currently learning web development and building my portfolio.</p>
            <p>Here are some things I love:</p>
            <ul>
                <li>Creating beautiful user interfaces</li>
                <li>Solving complex problems</li>
                <li>Learning new technologies</li>
                <li>Collaborating with others</li>
            </ul>
        </section>

        <section id="projects">
            <h2>My Projects</h2>
            <div class="projects">
                <div class="project-card">
                    <h3>Project One</h3>
                    <p>A brief description of your first project goes here.</p>
                    <a href="#">View Project</a>
                </div>
                <div class="project-card">
                    <h3>Project Two</h3>
                    <p>A brief description of your second project goes here.</p>
                    <a href="#">View Project</a>
                </div>
                <div class="project-card">
                    <h3>Project Three</h3>
                    <p>A brief description of your third project goes here.</p>
                    <a href="#">View Project</a>
                </div>
            </div>
        </section>

        <section id="contact">
            <h2>Get In Touch</h2>
            <p>Have a question or want to work together? Send me a message!</p>
            <form>
                <div>
                    <label for="name">Name:</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div>
                    <label for="email">Email:</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div>
                    <label for="message">Message:</label>
                    <textarea id="message" name="message" rows="5" required></textarea>
                </div>
                <button type="submit">Send Message</button>
            </form>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2024 My Portfolio. All rights reserved.</p>
        </div>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>
```

### Adding Images

1. Create an `images` folder in your portfolio directory
2. Copy your images there:

```bash
cp ~/Downloads/photo.jpg "images/my-photo.jpg"
```

3. Reference them in your HTML:

```html
<img src="images/my-photo.jpg" alt="Description of my photo">
```

### Creating Additional Pages

Create `about.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Me - My Portfolio</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <nav>
        <div class="container">
            <div class="logo">MyPortfolio</div>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="about.html">About</a></li>
                <li><a href="contact.html">Contact</a></li>
            </ul>
        </div>
    </nav>

    <header>
        <div class="container">
            <h1>About Me</h1>
            <p>Learn more about me</p>
        </div>
    </header>

    <main class="container">
        <section>
            <h2>My Journey</h2>
            <p>Here's a brief history of how I got started in web development...</p>
        </section>

        <section>
            <h2>My Skills</h2>
            <ul>
                <li>HTML & CSS</li>
                <li>JavaScript</li>
                <li>React</li>
                <li>Node.js</li>
            </ul>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2024 My Portfolio. All rights reserved.</p>
        </div>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>
```

---

## Testing and Debugging

### Checking if Your Changes Are Visible

1. **Hard Refresh**: Press `Ctrl+Shift+R` (or `Cmd+Shift+R` on Mac) to clear cache
2. **Check File Location**: Make sure your file is in the correct folder
3. **Check File Permissions**: Ensure nginx can read your files

### Verifying File Permissions

```bash
# Check current permissions
ls -la /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/

# Fix permissions if needed
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/index.html
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/css/*.css
chmod 644 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio/js/*.js
```

### Checking Logs

If something isn't working, check the logs:

```bash
# View recent access logs
tail -n 20 /var/log/nginx/access.log

# View error logs
tail -n 20 /var/log/nginx/error.log

# Watch logs in real-time
tail -f /var/log/nginx/error.log
```

---

## Common Beginner Mistakes

### Mistake 1: Forgetting the Semicolon

**Wrong:**
```nginx
server {
    listen 8080
    server_name localhost;
}
```

**Right:**
```nginx
server {
    listen 8080;
    server_name localhost;
}
```

### Mistake 2: Incorrect File Path

**Wrong:**
```nginx
root /home/user/portfolio;  # Wrong path
```

**Right:**
```nginx
root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;  # Correct path
```

### Mistake 3: Missing Index File

nginx needs an `index.html` file to serve the root directory.

**Solution:**
Create `index.html` in your portfolio folder if it doesn't exist.

### Mistake 4: Not Restarting Nginx After Changes

**Wrong:**
```bash
# Edit config file
nano /etc/nginx/sites-available/portfolio

# Try to access without restarting
```

**Right:**
```bash
# Edit config file
nano /etc/nginx/sites-available/portfolio

# Test configuration
sudo nginx -t

# Restart nginx
sudo systemctl restart nginx
```

### Mistake 5: Port Already in Use

**Error:**
```
Address already in use: 8080
```

**Solutions:**
1. Change to a different port in your config
2. Find and kill the process using port 8080:

```bash
# Find what's using port 8080
sudo lsof -i :8080

# Kill the process (replace PID with actual number)
sudo kill -9 [PID]
```

### Mistake 6: Permission Denied

**Error:**
```
403 Forbidden
```

**Solution:**
```bash
# Make sure nginx can read your files
sudo chmod -R 755 /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio
```

### Mistake 7: Typo in File Extension

**Wrong:**
```html
<a href="about.htm">About</a>  # Missing 'l'
```

**Right:**
```html
<a href="about.html">About</a>
```

### Mistake 8: Relative vs Absolute Paths

**Relative Path** (recommended for local links):
```html
<a href="about.html">About</a>
<a href="css/style.css">Styles</a>
```

**Absolute Path** (starts from root):
```html
<a href="/index.html">Home</a>  # Note the leading /
```

---

## Next Steps

1. [Guide.md](guide.md) - Reference for commands and file locations
2. [Security.md](security.md) - Security best practices

---

## Quick Reference

| Task | Command |
|------|---------|
| Start server | `sudo systemctl start nginx` |
| Stop server | `sudo systemctl stop nginx` |
| Restart server | `sudo systemctl restart nginx` |
| Test config | `sudo nginx -t` |
| View access logs | `tail -f /var/log/nginx/access.log` |
| View error logs | `tail -f /var/log/nginx/error.log` |
| Check file permissions | `ls -la /path/to/file` |
| Fix permissions | `chmod 644 filename` |

---

**Happy coding! Your local web server is now ready for development and testing.**