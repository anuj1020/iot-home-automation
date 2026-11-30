# Security Problem Statement Document

**Document ID:** SPS-NGINX-2024-001  
**Version:** 1.0  
**Classification:** Internal Use  
**Last Updated:** 2024  
**Document Owner:** System Administrator  
**Review Cycle:** Quarterly  

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Security Team | Initial document creation |

### Approval History

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Document Owner | System Administrator | 2024 | Approved |
| Technical Reviewer | Security Lead | 2024 | Approved |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
   - 1.1 Purpose of This Document
   - 1.2 Scope of Security Analysis
   - 1.3 Key Findings Overview
   - 1.4 Document Audience

2. [System Overview and Architecture](#2-system-overview-and-architecture)
   - 2.1 Current Infrastructure Description
   - 2.2 Network Topology
   - 2.3 Technology Stack
   - 2.4 Data Flow Diagrams
   - 2.5 System Components Inventory

3. [Threat Landscape Analysis](#3-threat-landscape-analysis)
   - 3.1 Types of Attackers
   - 3.2 Attack Vectors
   - 3.3 Common Attack Patterns for Web Servers
   - 3.4 Threat Intelligence for Local Development Servers

4. [Vulnerability Assessment](#4-vulnerability-assessment)
   - 4.1 Known Vulnerabilities in Nginx
   - 4.2 Configuration Weaknesses
   - 4.3 Operating System Vulnerabilities
   - 4.4 Application-Level Vulnerabilities
   - 4.5 Network-Level Vulnerabilities
   - 4.6 Vulnerability Scoring and Prioritization

5. [Risk Analysis and Impact Assessment](#5-risk-analysis-and-impact-assessment)
   - 5.1 Risk Matrix (Likelihood vs Impact)
   - 5.2 Asset Valuation
   - 5.3 Business Impact Analysis
   - 5.4 Risk Tolerance and Acceptance Criteria
   - 5.5 Risk Treatment Options

6. [Security Requirements](#6-security-requirements)
   - 6.1 Confidentiality Requirements
   - 6.2 Integrity Requirements
   - 6.3 Availability Requirements
   - 6.4 Authentication and Authorization Requirements
   - 6.5 Audit and Logging Requirements
   - 6.6 Data Protection Requirements

7. [Compliance and Regulatory Considerations](#7-compliance-and-regulatory-considerations)
   - 7.1 Data Protection Regulations
   - 7.2 Industry Standards
   - 7.3 Best Practices Adherence
   - 7.4 Compliance Gap Analysis

8. [Attack Scenarios and Use Cases](#8-attack-scenarios-and-use-cases)
   - 8.1 Detailed Attack Scenarios
   - 8.2 Attack Trees
   - 8.3 Kill Chain Analysis
   - 8.4 Real-World Examples

9. [Security Objectives and Success Criteria](#9-security-objectives-and-success-criteria)
   - 9.1 Primary Security Objectives
   - 9.2 Measurable Success Criteria
   - 9.3 Security Metrics and KPIs
   - 9.4 Security Maturity Model

10. [Constraints and Assumptions](#10-constraints-and-assumptions)
    - 10.1 Technical Constraints
    - 10.2 Resource Constraints
    - 10.3 Skill Level Constraints
    - 10.4 Environmental Assumptions
    - 10.5 Security Assumptions

11. [Stakeholder Analysis](#11-stakeholder-analysis)
    - 11.1 Who Is Affected
    - 11.2 Responsibilities Matrix
    - 11.3 Communication Requirements
    - 11.4 Stakeholder Sign-Off Process

12. [References and Standards](#12-references-and-standards)
    - 12.1 Industry Frameworks
    - 12.2 Documentation References
    - 12.3 External Resources

---

## 1. Executive Summary

### 1.1 Purpose of This Document

This Security Problem Statement Document provides a comprehensive analysis of the security posture for a local web server environment. The document serves multiple purposes:

- **Risk Identification**: Systematically identify and document all security risks associated with the nginx-based local web server hosting a personal portfolio and small projects
- **Decision Support**: Provide actionable intelligence for security investment decisions and prioritization
- **Baseline Establishment**: Create a security baseline against which future improvements can be measured
- **Educational Resource**: Serve as a learning document for understanding enterprise security practices in a controlled environment
- **Compliance Foundation**: Establish documentation that supports security compliance efforts

This document follows enterprise documentation standards used by major technology companies and aligns with industry frameworks including NIST Cybersecurity Framework, ISO 27001, and CIS Controls.

### 1.2 Scope of Security Analysis

#### In Scope

| Component | Description | Boundaries |
|-----------|-------------|------------|
| **Web Server Software** | Nginx web server running on port 8080 | Version-specific configuration and security settings |
| **Host Operating System** | Linux-based operating system hosting the web server | Operating system level security controls |
| **Network Layer** | Local network connectivity and firewall configuration | Inbound and outbound traffic controls |
| **Application Layer** | Static portfolio website and project files | HTML, CSS, JavaScript files served by nginx |
| **File System** | Portfolio files and configuration files | Permissions, access controls, and data protection |
| **User Access** | Administrator/developer access to the server | Authentication and authorization mechanisms |

#### Out of Scope

| Component | Reason |
|-----------|--------|
| **Physical Security** | Laptop physical security is outside the scope of this document |
| **Third-Party Services** | External services not directly managed by the server |
| **End-User Devices** | Security of devices accessing the server |
| **Cloud Infrastructure** | No cloud services are currently in use |
| **Database Security** | No databases are currently deployed |

#### Temporal Scope

This document represents a point-in-time analysis. Security assessments should be repeated:
- After significant configuration changes
- Following security incidents
- At minimum, quarterly intervals
- When new vulnerabilities are disclosed

### 1.3 Key Findings Overview

#### Critical Findings Summary

| ID | Finding | Severity | Status |
|----|---------|----------|--------|
| F-001 | No encryption in transit (HTTP only) | High | Open |
| F-002 | Default nginx configuration exposes server version | Medium | Open |
| F-003 | No authentication mechanism implemented | Medium | Open |
| F-004 | Firewall not configured | High | Open |
| F-005 | No security monitoring or alerting | Medium | Open |

#### Risk Summary Matrix

```
                    │ LOW │ MEDIUM │ HIGH │ CRITICAL │
                    │     │        │      │          │
────────────────────┼─────┼────────┼──────┼──────────┤
Likelihood          │  2  │   3    │  2   │    0     │
────────────────────┼─────┼────────┼──────┼──────────┤
Total Findings      │  5  │   8    │  4   │    0     │
```

#### Priority Recommendations

1. **Immediate (P1)**: Implement firewall rules to restrict network access
2. **Short-term (P2)**: Configure SSL/TLS for encrypted communications
3. **Short-term (P2)**: Implement authentication for administrative access
4. **Medium-term (P3)**: Establish security monitoring and logging
5. **Long-term (P4)**: Develop incident response procedures

### 1.4 Document Audience

| Audience | Purpose | Sections of Interest |
|----------|---------|---------------------|
| **System Administrator** | Implementation guidance | All sections |
| **Management** | Risk awareness and decisions | Executive Summary, Risk Analysis |
| **Security Team** | Technical assessment | Vulnerability Assessment, Attack Scenarios |
| **Beginner Learners** | Educational resource | System Overview, Threat Landscape |
| **Auditors** | Compliance verification | Compliance, Security Requirements |

---

## 2. System Overview and Architecture

### 2.1 Current Infrastructure Description

#### System Profile

| Attribute | Value | Notes |
|-----------|-------|-------|
| **Hostname** | localhost | Local development machine |
| **Operating System** | Linux | Ubuntu-based distribution |
| **Primary Role** | Web Server | Hosting portfolio and projects |
| **Environment Type** | Development/Personal | Non-production environment |
| **User Role** | Administrator/Developer | Single-user management |

#### Infrastructure Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                        LOCAL INFRASTRUCTURE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                     LAPTOP HARDWARE                          │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │   │
│  │  │    CPU      │  │   Memory    │  │   Storage   │         │   │
│  │  │   (Host)    │  │   (RAM)     │  │  (SSD/HDD)  │         │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘         │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                  OPERATING SYSTEM LAYER                      │   │
│  │  ┌──────────────────────────────────────────────────────┐   │   │
│  │  │                    Linux Kernel                       │   │   │
│  │  ├──────────────────────────────────────────────────────┤   │   │
│  │  │  System Services  │  Network Stack  │  File System   │   │   │
│  │  └──────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    APPLICATION LAYER                         │   │
│  │  ┌─────────────────────────────────────────────────────┐    │   │
│  │  │                    NGINX                             │    │   │
│  │  │              Web Server (Port 8080)                  │    │   │
│  │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │    │   │
│  │  │  │   Config    │  │   Logs      │  │  Portfolio  │  │    │   │
│  │  │  │   Files     │  │   Directory │  │   Files     │  │    │   │
│  │  │  └─────────────┘  └─────────────┘  └─────────────┘  │    │   │
│  │  └─────────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                     NETWORK LAYER                            │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │   │
│  │  │   Local     │  │   Network   │  │   Firewall  │         │   │
│  │  │   Loopback  │  │   Interface │  │   (UFW)     │         │   │
│  │  │   (127.0.0.1)│  │  (eth0/wlan0)│  │  (Optional) │         │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘         │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Server Configuration Summary

```nginx
# Current nginx configuration (simplified)
server {
    listen 8080;                    # Port: 8080 (non-privileged)
    server_name localhost;          # Hostname: localhost
    root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
    index index.html;               # Default document
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 2.2 Network Topology

#### Network Architecture Diagram

```
                    EXTERNAL NETWORK (Internet)
                              │
                              │ (Potential future exposure)
                              │
                    ┌─────────▼─────────┐
                    │    Router/Gateway │
                    │   (Home Network)  │
                    └─────────┬─────────┘
                              │
                              │ 192.168.1.x (Local Network)
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
     │  Other      │  │  YOUR       │  │  Other      │
     │  Devices    │  │  LAPTOP     │  │  Devices    │
     │  (Network)  │  │  (Server)   │  │  (Network)  │
     └─────────────┘  └──────┬──────┘  └─────────────┘
                             │
                             │ Local Access
                             │
                    ┌────────▼────────┐
                    │   Localhost     │
                    │   (127.0.0.1)   │
                    │                 │
                    │   NGINX:8080    │
                    │   (Web Server)  │
                    └─────────────────┘
```

#### Network Exposure Analysis

| Interface | IP Address | Exposure | Risk Level |
|-----------|------------|----------|------------|
| **Loopback** | 127.0.0.1 | Local only | Low |
| **WiFi/Ethernet** | 192.168.1.x | Local network | Medium |
| **Public IP** | (via ISP) | Potential external | High (if exposed) |

#### Port Utilization

| Port | Service | Protocol | Exposure | Status |
|------|---------|----------|----------|--------|
| 8080 | nginx | HTTP | Configurable | Active |
| 22 | SSH | Secure Shell | Configurable | Check status |
| 80 | HTTP | Standard web | Typically blocked | Not in use |
| 443 | HTTPS | Secure web | Typically blocked | Not in use |

### 2.3 Technology Stack

#### Complete Technology Inventory

| Layer | Component | Version | Purpose | Support Status |
|-------|-----------|---------|---------|----------------|
| **Web Server** | nginx | Latest stable | HTTP server | Active |
| **OS** | Linux (Ubuntu) | Current LTS | Host platform | Active support |
| **Frontend** | HTML/CSS/JS | N/A | Static content | N/A |
| **Network** | UFW | Current | Firewall | Active |

#### Dependency Analysis

```
nginx (Web Server)
├── OpenSSL (SSL/TLS library)
├── PCRE (Regular expressions)
├── zlib (Compression)
└── System libraries (glibc, etc.)

Linux Operating System
├── Kernel (Hardware abstraction)
├── systemd (Service management)
├── NetworkManager (Network configuration)
└── UFW (Firewall management)
```

---

### 2.4 Data Flow Diagrams

#### Level 0: Context Diagram

```
                    ┌─────────────────────┐
                    │                     │
   ┌───────────────►│     WEB SERVER      │◄───────────────┐
   │                │    (nginx:8080)     │                │
   │                │                     │                │
   │  HTTP Request  └─────────────────────┘  HTTP Response │
   │                                           │
   │                                           │
┌──▼──────────────────┐              ┌─────────▼───────────┐
│                     │              │                     │
│   LOCAL USER        │              │   BROWSER           │
│   (Administrator)   │              │   (Display Content) │
│                     │              │                     │
└─────────────────────┘              └─────────────────────┘
```

#### Level 1: Data Flow

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           DATA FLOW DIAGRAM                              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────┐      HTTP Request      ┌──────────────────────────────┐    │
│  │         │ ─────────────────────► │                              │    │
│  │ BROWSER │                        │        NGINX SERVER          │    │
│  │         │ ◄───────────────────── │                              │    │
│  └─────────┘      HTTP Response     │  ┌────────────────────────┐  │    │
│                                      │  │ 1. Receive Request     │  │    │
│                                      │  │ 2. Parse URL           │  │    │
│                                      │  │ 3. Check Permissions   │  │    │
│                                      │  │ 4. Locate File         │  │    │
│                                      │  │ 5. Read Content        │  │    │
│                                      │  │ 6. Send Response       │  │    │
│                                      │  └────────────────────────┘  │    │
│                                      └──────────────┬───────────────┘    │
│                                                     │                    │
│                                                     │ File Access        │
│                                                     ▼                    │
│                                      ┌──────────────────────────────┐   │
│                                      │      FILE SYSTEM              │   │
│                                      │  /portfolio/*.html            │   │
│                                      │  /portfolio/css/*.css         │   │
│                                      │  /portfolio/js/*.js           │   │
│                                      └──────────────────────────────┘   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

#### Request Processing Flow

```
Browser Request: GET /index.html
         │
         ▼
┌────────────────────────────────────────────────────────────────────┐
│ Step 1: Request Reception                                          │
│ - nginx receives HTTP request on port 8080                        │
│ - Request parsed: Method=GET, Path=/index.html                    │
└────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────────┐
│ Step 2: Security Checks                                            │
│ - Path traversal prevention                                        │
│ - File permission verification                                     │
│ - Allowed file type check                                          │
└────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────────┐
│ Step 3: File Location                                              │
│ - Translate URL to file path                                       │
│ - Check if file exists                                             │
│ - Apply directory index if needed                                  │
└────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────────┐
│ Step 4: Response Generation                                        │
│ - Read file content                                                │
│ - Determine content type (text/html, etc.)                        │
│ - Set HTTP headers                                                 │
│ - Send response body                                               │
└────────────────────────────────────────────────────────────────────┘
         │
         ▼
Browser receives: HTTP 200 OK + HTML content
```

### 2.5 System Components Inventory

#### Hardware Inventory

| Component | Specification | Security Relevance |
|-----------|---------------|-------------------|
| **Processor** | Laptop CPU | Supports encryption operations |
| **Memory** | System RAM | Sufficient for nginx operations |
| **Storage** | Local disk | Contains all web files and configs |
| **Network** | WiFi/Ethernet | Network interface exposure |

#### Software Inventory

| Category | Component | Location | Criticality |
|----------|-----------|----------|-------------|
| **Web Server** | nginx | /usr/sbin/nginx | Critical |
| **Configuration** | nginx.conf | /etc/nginx/nginx.conf | Critical |
| **Site Config** | portfolio | /etc/nginx/sites-available/ | Critical |
| **Web Content** | HTML/CSS/JS | /portfolio/ | Medium |
| **Logs** | Access/Error logs | /var/log/nginx/ | High |
| **SSL Certs** | (Not configured) | N/A | N/A |

#### File System Structure

```
/
├── etc/
│   └── nginx/
│       ├── nginx.conf              (Main configuration)
│       ├── sites-available/        (Site configurations)
│       │   └── portfolio           (Portfolio site config)
│       └── sites-enabled/          (Active site links)
│           └── portfolio -> ../sites-available/portfolio
├── var/
│   └── log/
│       └── nginx/
│           ├── access.log          (Access logs)
│           └── error.log           (Error logs)
└── home/
    └── anuj/
        └── Desktop/
            └── Workspace/
                └── iot-home-automation/
                    └── Linux Server/
                        └── portfolio/     (Web content)
                            ├── index.html
                            ├── css/
                            └── js/
```

---

## 3. Threat Landscape Analysis

### 3.1 Types of Attackers

Understanding potential adversaries helps in designing appropriate security controls. For a local development server, the threat actors vary significantly in capability and motivation.

#### Threat Actor Categories

| Category | Capability | Motivation | Likelihood | Description |
|----------|------------|------------|------------|-------------|
| **Script Kiddies** | Low | Curiosity, bragging rights | Medium | Use pre-made tools without understanding; scan random IPs for vulnerable services |
| **Opportunistic Attackers** | Low-Medium | Resource theft | Low | Automated scanners looking for open ports and misconfigured services |
| **Organized Crime** | High | Financial gain | Very Low | Target valuable assets; unlikely to target personal development servers |
| **Nation-State** | Very High | Espionage, sabotage | Negligible | Advanced capabilities; not relevant for personal portfolio |
| **Insiders** | Variable | Various | Low | Family members, roommates with physical access to the laptop |
| **Automated Bots** | Low | Propagation, crypto mining | Medium | Internet-wide scanners that may discover exposed services |

#### Detailed Threat Actor Profiles

**1. Script Kiddies**
- **Description**: Individuals with limited technical skills who use pre-made tools and scripts
- **Capabilities**: Basic scanning tools, exploit scripts found online
- **Likelihood**: Medium - they scan wide IP ranges randomly
- **Impact Potential**: Low to Medium - may deface or disrupt services
- **Mitigation**: Basic security hygiene (firewall, updates, strong passwords)

**2. Opportunistic Attackers**
- **Description**: Attackers looking for easy targets with minimal effort
- **Capabilities**: Automated scanning, known exploit tools
- **Likelihood**: Low-Medium - if service is exposed to internet
- **Impact Potential**: Medium - may use server for crypto mining, spam relay
- **Mitigation**: Network segmentation, access controls

**3. Organized Crime Groups**
- **Description**: Professional criminals with significant resources
- **Capabilities**: Advanced tools, custom malware, social engineering
- **Likelihood**: Very Low - personal servers are not valuable targets
- **Impact Potential**: High - would cause significant damage if targeted
- **Mitigation**: Professional security controls (likely not required here)

**4. Nation-State Actors**
- **Description**: Government-sponsored advanced persistent threats (APTs)
- **Capabilities**: Zero-day exploits, sophisticated techniques
- **Likelihood**: Negligible - no strategic value in personal portfolio
- **Impact Potential**: Critical - if somehow targeted
- **Mitigation**: Not applicable for this threat level

**5. Insider Threats**
- **Description**: People with physical access to the laptop
- **Capabilities**: Direct access to hardware and local network
- **Likelihood**: Low - depends on living situation
- **Impact Potential**: Medium - could access files, modify configurations
- **Mitigation**: Screen locks, encrypted storage, user separation

**6. Automated Bots and Malware**
- **Description**: Internet-wide scanning and propagation tools
- **Capabilities**: Mass scanning, exploitation of known vulnerabilities
- **Likelihood**: Medium-High - if service is exposed to internet
- **Impact Potential**: Medium - automated exploitation
- **Mitigation**: Firewalls, regular updates, monitoring

### 3.2 Attack Vectors

Attack vectors are the paths adversaries use to gain access to systems.

#### Network-Based Attack Vectors

| Vector | Description | Risk Level | Mitigation |
|--------|-------------|------------|------------|
| **Port Scanning** | Discovery of open services | Medium | Firewall rules, service hardening |
| **Man-in-the-Middle** | Interception of network traffic | High (local network) | SSL/TLS encryption |
| **DDoS Attacks** | Overwhelming the service | Low | Rate limiting, bandwidth controls |
| **Network Sniffing** | Capturing unencrypted traffic | High (shared network) | HTTPS implementation |

#### Application-Level Attack Vectors

| Vector | Description | Risk Level | Mitigation |
|--------|-------------|------------|------------|
| **Path Traversal** | Accessing files outside web root | Medium | Input validation, nginx configuration |
| **Directory Listing** | Exposing file structure | Medium | `autoindex off;` configuration |
| **XSS (Cross-Site Scripting)** | Injecting malicious scripts | Low (static site) | Content Security Policy, input sanitization |
| **Information Disclosure** | Leaking sensitive data | Medium | Error handling, version hiding |

#### Operating System Attack Vectors

| Vector | Description | Risk Level | Mitigation |
|--------|-------------|------------|------------|
| **Privilege Escalation** | Gaining elevated access | Medium | User permissions, sudo configuration |
| **Service Exploitation** | Vulnerabilities in running services | Medium | Regular updates, service minimization |
| **Kernel Exploits** | Operating system vulnerabilities | Low | Kernel updates, secure configuration |
| **Physical Access** | Direct access to hardware | Low | Disk encryption, screen lock |

#### Social Engineering Attack Vectors

| Vector | Description | Risk Level | Mitigation |
|--------|-------------|------------|------------|
| **Phishing** | Deceptive emails or messages | Medium | User awareness, verification procedures |
| **Credential Theft** | Stealing passwords through deception | Medium | Strong authentication, password managers |
| **Social Manipulation** | Exploiting trust relationships | Low | Security policies, verification |

### 3.3 Common Attack Patterns for Web Servers

Understanding common attack patterns helps anticipate and prevent security incidents.

#### OWASP Top 10 Relevance Assessment

| OWASP Category | Relevance to Static Site | Risk Level | Notes |
|----------------|-------------------------|------------|-------|
| A01: Broken Access Control | Medium | Medium | No authentication implemented |
| A02: Cryptographic Failures | High | High | No SSL/TLS encryption |
| A03: Injection | Low | Low | Static content, no database |
| A04: Insecure Design | Medium | Medium | Basic configuration needs hardening |
| A05: Security Misconfiguration | High | High | Default configuration used |
| A06: Vulnerable Components | Medium | Medium | Dependent on update frequency |
| A07: Authentication Failures | Medium | Medium | No authentication system |
| A08: Software and Data Integrity | Low | Low | Static content from trusted source |
| A09: Security Logging Failures | High | Medium | Logging not actively monitored |
| A10: SSRF | Low | Low | No backend requests made |

#### Common Attack Patterns for nginx Servers

**Pattern 1: Information Gathering**

```
Attack Flow:
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Port Scan    │────►│ Version      │────►│ Directory    │
│ (Discover    │     │ Detection    │     │ Enumeration  │
│  Port 8080)  │     │ (nginx ver)  │     │ (Find files) │
└──────────────┘     └──────────────┘     └──────────────┘
         │                  │                     │
         ▼                  ▼                     ▼
┌──────────────────────────────────────────────────────────┐
│ Attacker gains information about:                        │
│ - Server software and version                           │
│ - Directory structure                                    │
│ - Configuration details                                  │
│ - Potential vulnerabilities                             │
└──────────────────────────────────────────────────────────┘
```

**Pattern 2: Denial of Service**

```
Attack Flow:
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Flood        │────►│ Server       │────►│ Service      │
│ Requests     │     │ Resources    │     │ Unavailable  │
│ (High rate)  │     │ Exhausted    │     │ (DoS)        │
└──────────────┘     └──────────────┘     └──────────────┘

Mitigation:
- Rate limiting: limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;
- Connection limiting: limit_conn_zone $binary_remote_addr zone=addr:10m;
- Worker process limits: worker_connections 1024;
```

**Pattern 3: Path Traversal**

```
Attack Flow:
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Craft        │────►│ Attempt      │────►│ Access       │
│ Malicious    │     │ Directory    │     │ Sensitive    │
│ Request      │     │ Escape       │     │ Files        │
└──────────────┘     └──────────────┘     └──────────────┘

Example Attack:
GET /../../../etc/passwd HTTP/1.1

nginx Protection:
location / {
    try_files $uri $uri/ =404;  # Prevents path traversal
}
```

---

### 3.4 Threat Intelligence for Local Development Servers

#### Current Threat Landscape

Based on current security research and threat intelligence, the following trends affect local development servers:

**Trend 1: Automated Scanning**
- Internet-wide scanning occurs continuously
- New services are discovered within hours of exposure
- Default ports and services are primary targets
- **Implication**: Even brief internet exposure can result in detection

**Trend 2: Ransomware Targeting**
- Ransomware increasingly targets Linux servers
- Web servers are common entry points
- Data loss risk is significant
- **Implication**: Backup and recovery planning essential

**Trend 3: Cryptojacking**
- Attackers seek computing resources for cryptocurrency mining
- Web servers are prime targets due to always-on nature
- Performance degradation is often first sign
- **Implication**: Monitor resource usage for anomalies

**Trend 4: Supply Chain Attacks**
- Compromised packages and dependencies
- Even static sites can be affected by compromised tools
- **Implication**: Verify integrity of downloaded tools and packages

#### Threat Intelligence Summary

| Threat | Trend | Impact | Relevance |
|--------|-------|--------|-----------|
| Automated Scanning | Increasing | Discovery | High if exposed |
| Ransomware | Stable-High | Data loss | Medium |
| Cryptojacking | Increasing | Performance | Medium |
| Web Shell Deployment | Stable | Compromise | Low (static) |
| DDoS | Stable | Availability | Low |

---

## 4. Vulnerability Assessment

### 4.1 Known Vulnerabilities in Nginx

#### Historical Vulnerability Analysis

Nginx has a strong security track record with relatively few critical vulnerabilities.

| CVE | Severity | Affected Versions | Description | Status |
|-----|----------|------------------|-------------|--------|
| CVE-2021-23017 | Critical | < 1.21.0 | DNS resolver off-by-one | Patched in current |
| CVE-2019-20372 | Medium | < 1.17.5 | Request body processing | Patched in current |
| CVE-2019-9511 | High | HTTP/2 implementations | HTTP/2 DoS | Check HTTP/2 status |
| CVE-2018-16843 | Medium | < 1.15.6 | Memory leak in mail module | Not applicable |
| CVE-2018-16844 | Medium | < 1.15.6 | CPU exhaustion in mail module | Not applicable |

**Recommendation**: Always run the latest stable version of nginx. Current stable versions have addressed all known critical vulnerabilities.

#### Checking Current Nginx Version

```bash
# Check nginx version
nginx -v

# Expected output
nginx version: nginx/1.x.x

# Verify modules loaded
nginx -V
```

#### Vulnerability Scanning Tools

| Tool | Purpose | Usage |
|------|---------|-------|
| `nginx -V` | Version and modules check | Built-in |
| `nikto` | Web server scanner | `nikto -h http://localhost:8080` |
| `nmap` | Port and service detection | `nmap -sV localhost` |
| `OWASP ZAP` | Security scanning | GUI-based comprehensive scanning |

### 4.2 Configuration Weaknesses

#### Current Configuration Assessment

| Configuration Item | Current State | Risk | Recommendation |
|-------------------|---------------|------|----------------|
| Server Tokens | Default (On) | Medium | Set `server_tokens off;` |
| Directory Listing | Not configured | Medium | Set `autoindex off;` |
| SSL/TLS | Not enabled | High | Implement HTTPS |
| Rate Limiting | Not configured | Medium | Add rate limiting |
| Error Pages | Default | Low | Custom error pages |
| Access Logging | Enabled | None | Ensure logs monitored |
| Error Logging | Enabled | None | Ensure logs monitored |

#### Server Version Exposure

**Problem**: By default, nginx includes its version number in HTTP response headers and error pages.

**Risk**: Attackers can use version information to identify known vulnerabilities.

**Detection**:
```bash
curl -I http://localhost:8080
# Look for: Server: nginx/x.x.x
```

**Fix**:
```nginx
# In nginx.conf http block
http {
    server_tokens off;
    # ... other configuration
}
```

**Verification**:
```bash
# After fix, header should show:
# Server: nginx
# (without version number)
```

#### Directory Listing Exposure

**Problem**: If no index file exists, nginx may list directory contents.

**Risk**: Exposes file structure and potentially sensitive files.

**Detection**: Navigate to a directory without index.html - if file list appears, vulnerable.

**Fix**:
```nginx
server {
    # ... other configuration
    location / {
        autoindex off;  # Explicitly disable
        try_files $uri $uri/ =404;
    }
}
```

### 4.3 Operating System Vulnerabilities

#### Linux Security Assessment

| Area | Status | Risk | Action Required |
|------|--------|------|-----------------|
| Kernel Updates | Verify | Medium | Regular updates |
| Package Security | Verify | Medium | Security patches |
| User Permissions | Single user | Medium | Principle of least privilege |
| Services Running | Verify | Medium | Minimize running services |
| Network Services | Verify | Medium | Close unnecessary ports |

#### Security Hardening Checklist

```bash
# 1. Check for security updates
sudo apt update
sudo apt list --upgradable

# 2. Install security updates
sudo apt upgrade

# 3. Check running services
systemctl list-units --type=service --state=running

# 4. Check open ports
sudo ss -tlnp

# 5. Check user accounts
cat /etc/passwd | grep -v nologin
```

### 4.4 Application-Level Vulnerabilities

#### Static Content Security

| Vulnerability Type | Applicability | Risk Level | Mitigation |
|-------------------|---------------|------------|------------|
| XSS (Stored) | Not applicable | N/A | Static content only |
| XSS (Reflected) | Possible if user input reflected | Low | Input validation |
| SQL Injection | Not applicable | N/A | No database |
| CSRF | Not applicable | N/A | No stateful operations |
| Content Injection | Possible via file upload | Medium | File integrity checks |

#### Client-Side Security Headers

Even static sites should implement security headers.

| Header | Purpose | Risk if Missing | Recommendation |
|--------|---------|-----------------|----------------|
| X-Frame-Options | Prevent clickjacking | Medium | `add_header X-Frame-Options "SAMEORIGIN";` |
| X-Content-Type-Options | Prevent MIME sniffing | Medium | `add_header X-Content-Type-Options "nosniff";` |
| X-XSS-Protection | XSS filter (legacy) | Low | `add_header X-XSS-Protection "1; mode=block";` |
| Content-Security-Policy | Control resource loading | Medium | Implement CSP policy |
| Referrer-Policy | Control referrer info | Low | `add_header Referrer-Policy "strict-origin-when-cross-origin";` |

#### Security Headers Configuration

```nginx
server {
    listen 8080;
    server_name localhost;
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    # Content Security Policy (adjust based on needs)
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline';" always;
    
    # ... rest of configuration
}
```

### 4.5 Network-Level Vulnerabilities

#### Network Security Assessment

| Vulnerability | Current State | Risk | Mitigation |
|---------------|---------------|------|------------|
| Unencrypted Traffic | HTTP only | High | Implement TLS |
| Network Exposure | Unknown | Medium | Configure firewall |
| Port Exposure | Unknown | Medium | Close unnecessary ports |
| Service Discovery | Possible | Medium | Hide server version |

#### Firewall Configuration Assessment

**Current Status**: Firewall status needs verification.

**Risk**: Without proper firewall rules, the service may be accessible from unintended network segments.

**Check Firewall Status**:
```bash
# Check UFW status
sudo ufw status verbose

# If inactive, check available profiles
sudo ufw app list
```

**Recommended Configuration**:
```bash
# Enable firewall
sudo ufw enable

# Allow SSH (essential!)
sudo ufw allow OpenSSH

# For local-only access (most secure)
sudo ufw deny 8080

# For local network access
sudo ufw allow from 192.168.1.0/24 to any port 8080

# For localhost only (most restrictive)
# Bind nginx to 127.0.0.1:8080
```

### 4.6 Vulnerability Scoring and Prioritization

#### CVSS Scoring Methodology

The Common Vulnerability Scoring System (CVSS) provides a standardized method for rating vulnerabilities.

| CVSS Score | Severity | Priority | Response Time |
|------------|----------|----------|---------------|
| 9.0 - 10.0 | Critical | P1 | Immediate |
| 7.0 - 8.9 | High | P2 | Within 1 week |
| 4.0 - 6.9 | Medium | P3 | Within 1 month |
| 0.1 - 3.9 | Low | P4 | Within 3 months |

#### Vulnerability Prioritization Matrix

| ID | Vulnerability | CVSS | Priority | Business Impact | Effort |
|----|--------------|------|----------|-----------------|--------|
| V-001 | No SSL/TLS | 8.1 | P1 | High | Medium |
| V-002 | No Firewall | 7.5 | P1 | High | Low |
| V-003 | Server Version Exposed | 5.3 | P3 | Medium | Low |
| V-004 | No Rate Limiting | 5.3 | P3 | Low | Low |
| V-005 | Missing Security Headers | 4.3 | P4 | Low | Low |

---

## 5. Risk Analysis and Impact Assessment

### 5.1 Risk Matrix (Likelihood vs Impact)

#### Risk Assessment Framework

Risk is calculated as: **Risk = Likelihood × Impact**

| Scale | Value | Description |
|-------|-------|-------------|
| **Likelihood** | | |
| Very Low | 1 | Unlikely to occur; no known threats |
| Low | 2 | Possible but unlikely; limited threats |
| Medium | 3 | May occur; moderate threats exist |
| High | 4 | Likely to occur; significant threats |
| Very High | 5 | Almost certain; active threats |
| **Impact** | | |
| Negligible | 1 | No significant effect |
| Minor | 2 | Limited, recoverable impact |
| Moderate | 3 | Significant but manageable |
| Major | 4 | Serious consequences |
| Critical | 5 | Severe, potentially unrecoverable |

#### Risk Matrix Visualization

```
                         IMPACT
              │ Negligible │ Minor │ Moderate │ Major │ Critical │
              │    (1)     │  (2)  │   (3)    │  (4)  │   (5)    │
──────────────┼────────────┼───────┼──────────┼───────┼──────────┤
Very High (5) │     5      │  10   │    15    │  20   │    25    │
──────────────┼────────────┼───────┼──────────┼───────┼──────────┤
High (4)      │     4      │   8   │    12    │  16   │    20    │
──────────────┼────────────┼───────┼──────────┼───────┼──────────┤
LIKELIHOOD    │            │       │          │       │          │
Medium (3)    │     3      │   6   │     9    │  12   │    15    │
──────────────┼────────────┼───────┼──────────┼───────┼──────────┤
Low (2)       │     2      │   4   │     6    │   8   │    10    │
──────────────┼────────────┼───────┼──────────┼───────┼──────────┤
Very Low (1)  │     1      │   2   │     3    │   4   │     5    │
──────────────┴────────────┴───────┴──────────┴───────┴──────────┘

Risk Levels:
  1-4:   LOW (Green)       - Accept or monitor
  5-9:   MEDIUM (Yellow)   - Treat or mitigate
  10-15: HIGH (Orange)     - Priority treatment
  16-25: CRITICAL (Red)    - Immediate action required
```

#### Identified Risks for Local Web Server

| Risk ID | Risk Description | Likelihood | Impact | Risk Score | Level |
|---------|------------------|------------|--------|------------|-------|
| R-001 | Data interception on local network | 4 | 4 | 16 | HIGH |
| R-002 | Unauthorized network access | 3 | 3 | 9 | MEDIUM |
| R-003 | Service disruption (DoS) | 2 | 3 | 6 | MEDIUM |
| R-004 | Data loss (no backup) | 2 | 4 | 8 | MEDIUM |
| R-005 | Information disclosure (version) | 3 | 2 | 6 | MEDIUM |
| R-006 | Malicious file modification | 2 | 4 | 8 | MEDIUM |
| R-007 | Insider unauthorized access | 2 | 3 | 6 | MEDIUM |
| R-008 | Supply chain compromise | 1 | 4 | 4 | LOW |

### 5.2 Asset Valuation

#### Asset Classification Framework

| Classification | Description | Examples | Protection Level |
|---------------|-------------|----------|------------------|
| **Critical** | Essential for operations | Configuration files, keys | Highest |
| **High** | Important but replaceable | Portfolio content | High |
| **Medium** | Useful but recreatable | Logs, temporary files | Medium |
| **Low** | Replaceable, low impact | Public content | Standard |

#### Asset Inventory and Valuation

| Asset | Type | Classification | Value | Replacement Cost | Criticality |
|-------|------|---------------|-------|------------------|-------------|
| nginx Configuration | Config | Critical | High | 2-4 hours work | High |
| SSL Certificates | Security | Critical | High | 1-2 hours setup | High |
| Portfolio HTML | Content | High | Medium | 1-4 hours work | Medium |
| Portfolio CSS/JS | Content | High | Medium | 2-8 hours work | Medium |
| nginx Logs | Operational | Medium | Low | Regenerated | Low |
| Server SSH Keys | Security | Critical | High | 1-2 hours setup | High |
| Personal Data | Data | Critical | High | Irreplaceable | Critical |

### 5.3 Business Impact Analysis

#### Impact Categories

| Category | Low Impact | Medium Impact | High Impact |
|----------|------------|---------------|-------------|
| **Operational** | Minor inconvenience | Work disruption | Complete outage |
| **Financial** | No financial loss | Minor costs | Significant costs |
| **Reputational** | No reputation damage | Minor embarrassment | Serious reputation harm |
| **Legal** | No legal implications | Minor compliance issue | Legal liability |
| **Data** | No data loss | Recoverable loss | Permanent loss |

#### Business Impact Scenarios

**Scenario 1: Server Compromise**

| Impact Area | Assessment | Details |
|-------------|------------|---------|
| Operational | Medium | Server unavailable during recovery |
| Financial | Low | No direct financial impact |
| Reputational | Low | Personal project, limited exposure |
| Legal | Low | No sensitive data involved |
| Data | Medium | May need to restore from backup |
| **Overall** | **Medium** | Manageable with proper backups |

**Scenario 2: Data Interception**

| Impact Area | Assessment | Details |
|-------------|------------|---------|
| Operational | Low | Operations continue normally |
| Financial | Low | No financial data to intercept |
| Reputational | Low | Personal project exposure limited |
| Legal | Low | No sensitive data |
| Data | Low | Only public portfolio data |
| **Overall** | **Low-Medium** | Privacy concern, limited impact |

**Scenario 3: Complete Data Loss**

| Impact Area | Assessment | Details |
|-------------|------------|---------|
| Operational | High | Complete rebuild required |
| Financial | Low | Time investment only |
| Reputational | Medium | Project timeline impact |
| Legal | Low | No legal data |
| Data | High | Portfolio work lost |
| **Overall** | **Medium** | Rebuild possible with backup |

### 5.4 Risk Tolerance and Acceptance Criteria

#### Risk Tolerance Framework

| Risk Level | Tolerance | Approval Authority | Review Frequency |
|------------|-----------|-------------------|------------------|
| LOW | Acceptable | None required | Annual |
| MEDIUM | Conditionally Acceptable | User/Owner | Quarterly |
| HIGH | Not Acceptable | Requires mitigation | Immediate |
| CRITICAL | Not Acceptable | Immediate action required | N/A |

#### Risk Acceptance Criteria

Risks may be accepted if ALL of the following conditions are met:

1. **Business Justification**: The cost of mitigation significantly exceeds the potential loss
2. **No Alternative Controls**: No reasonable alternative controls exist
3. **Monitoring in Place**: Adequate monitoring can detect the risk materializing
4. **Documented Approval**: Risk acceptance is formally documented
5. **Time-Bound**: Acceptance has a defined expiration date

#### Current Risk Acceptance Statement

The following risks are acknowledged and accepted for the local development server:

| Risk | Acceptance Reason | Review Date | Mitigation Planned |
|------|-------------------|-------------|-------------------|
| Information disclosure (version) | Low impact, easy to fix | 2024-Q4 | Yes - P3 |
| No security monitoring | Low traffic, personal use | 2024-Q4 | Yes - P4 |
| Supply chain compromise | Low probability | 2025-Q1 | No |

### 5.5 Risk Treatment Options

#### Risk Treatment Strategies

| Strategy | Description | When to Use |
|----------|-------------|-------------|
| **Avoid** | Eliminate the risk by removing the cause | When risk outweighs benefit |
| **Transfer** | Shift risk to third party (insurance, cloud) | When third party better handles risk |
| **Mitigate** | Implement controls to reduce likelihood/impact | Most common approach |
| **Accept** | Acknowledge risk without action | When mitigation cost exceeds risk |

#### Risk Treatment Plan

| Risk ID | Risk | Treatment | Actions | Owner | Timeline |
|---------|------|-----------|---------|-------|----------|
| R-001 | Data interception | Mitigate | Implement SSL/TLS | Admin | P2 |
| R-002 | Unauthorized access | Mitigate | Configure firewall | Admin | P1 |
| R-003 | DoS | Mitigate | Rate limiting, monitoring | Admin | P3 |
| R-004 | Data loss | Mitigate | Backup procedures | Admin | P3 |
| R-005 | Version disclosure | Mitigate | `server_tokens off;` | Admin | P3 |
| R-006 | File modification | Mitigate | File permissions, integrity | Admin | P3 |
| R-007 | Insider access | Accept | Single user, physical security | Admin | N/A |
| R-008 | Supply chain | Accept | Low probability | Admin | N/A |

---

## 6. Security Requirements

### 6.1 Confidentiality Requirements

Confidentiality ensures that information is accessible only to authorized individuals.

#### Data Classification

| Classification | Description | Examples | Protection Requirements |
|---------------|-------------|----------|------------------------|
| **Public** | Intentionally public information | Portfolio content | No special protection |
| **Internal** | Not for external sharing | Configuration details | Access controls, non-disclosure |
| **Confidential** | Sensitive business/personal | Credentials, keys | Encryption, strict access control |
| **Secret** | Highly sensitive | Private keys, passwords | Strong encryption, minimal access |

#### Confidentiality Requirements Matrix

| Requirement ID | Requirement | Priority | Implementation |
|----------------|------------|----------|----------------|
| C-001 | All configuration files shall be accessible only to authorized administrators | High | File permissions (600/700) |
| C-002 | Server version information shall not be exposed to clients | Medium | `server_tokens off;` |
| C-003 | Network traffic shall be encrypted when containing sensitive data | High | SSL/TLS implementation |
| C-004 | Log files shall be protected from unauthorized access | Medium | File permissions, rotation |
| C-005 | Backup files shall be encrypted and access-controlled | High | Encryption, secure storage |

#### Encryption Requirements

| Data State | Requirement | Standard |
|------------|-------------|-----------|
| **Data at Rest** | Sensitive files encrypted | AES-256 |
| **Data in Transit** | HTTPS for all connections | TLS 1.2+ |
| **Data in Processing** | Minimize sensitive data exposure | Secure coding |

### 6.2 Integrity Requirements

Integrity ensures that data and systems are not modified without authorization.

#### Integrity Controls

| Asset | Integrity Requirement | Control Measure |
|-------|----------------------|-----------------|
| Configuration files | Prevent unauthorized modification | File permissions, checksums |
| Web content | Ensure content authenticity | Version control, permissions |
| Log files | Prevent tampering or deletion | Append-only, backups |
| System binaries | Detect unauthorized changes | Package verification |

#### Integrity Requirements Matrix

| Requirement ID | Requirement | Priority | Implementation |
|----------------|------------|----------|----------------|
| I-001 | All web content shall be protected from unauthorized modification | High | File permissions, version control |
| I-002 | Configuration changes shall be logged | Medium | Audit logging |
| I-003 | File integrity shall be verifiable | Medium | Checksums, version control |
| I-004 | Backup integrity shall be verifiable | Medium | Backup verification |
| I-005 | System packages shall be from trusted sources | High | Official repositories only |

#### File Integrity Monitoring

```bash
# Create baseline checksums
find /etc/nginx -type f -exec sha256sum {} \; > /var/security/nginx-config.checksums
find /home/anuj/Desktop/Workspace/iot-home-automation/Linux\ Server/portfolio -type f -exec sha256sum {} \; > /var/security/portfolio.checksums

# Verify integrity
sha256sum -c /var/security/nginx-config.checksums
sha256sum -c /var/security/portfolio.checksums

# Schedule regular checks (cron)
# 0 6 * * * /usr/bin/sha256sum -c /var/security/nginx-config.checksums > /var/log/integrity.log 2>&1
```

### 6.3 Availability Requirements

Availability ensures that systems and data are accessible when needed.

#### Availability Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Uptime** | 99% (for personal use) | Monthly uptime monitoring |
| **Recovery Time Objective (RTO)** | 4 hours | Time to restore service |
| **Recovery Point Objective (RPO)** | 24 hours | Maximum data loss window |
| **Planned Maintenance** | Monthly window | Scheduled updates |

#### Availability Requirements Matrix

| Requirement ID | Requirement | Priority | Implementation |
|----------------|------------|----------|----------------|
| A-001 | Server shall be available during intended usage hours | Medium | Service monitoring, startup scripts |
| A-002 | Service shall automatically restart on failure | High | systemd configuration |
| A-003 | Recovery procedures shall restore service within RTO | Medium | Documentation, backups |
| A-004 | Data shall be recoverable within RPO | Medium | Regular backups |
| A-005 | Service shall withstand reasonable load | Medium | Resource monitoring, limits |

#### Service Availability Configuration

```bash
# Enable nginx to start on boot
sudo systemctl enable nginx

# Configure automatic restart on failure
# In systemd service override:
sudo systemctl edit nginx

# Add:
[Service]
Restart=always
RestartSec=5s

# Check service status
sudo systemctl status nginx
```

### 6.4 Authentication and Authorization Requirements

Authentication verifies identity; authorization determines access rights.

#### Authentication Requirements

| Requirement ID | Requirement | Priority | Status |
|----------------|------------|----------|--------|
| AA-001 | Administrative access shall require authentication | High | Not implemented |
| AA-002 | Authentication shall use strong passwords or keys | High | To be implemented |
| AA-003 | Failed authentication attempts shall be limited | Medium | Rate limiting needed |
| AA-004 | Authentication events shall be logged | High | Logging enabled |

#### Authorization Requirements

| Requirement ID | Requirement | Priority | Status |
|----------------|------------|----------|--------|
| AA-005 | Access control shall follow principle of least privilege | High | Partial |
| AA-006 | File access shall be limited to necessary users | High | Needs review |
| AA-007 | Administrative functions shall be segregated | Medium | Single user (acceptable) |

#### Implementation: Basic Authentication

```nginx
# Install Apache utilities
sudo apt install apache2-utils

# Create password file
sudo htpasswd -c /etc/nginx/.htpasswd admin

# Configure nginx
server {
    listen 8080;
    server_name localhost;
    
    # Basic authentication
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    location / {
        root /home/anuj/Desktop/Workspace/iot-home-automation/Linux Server/portfolio;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

### 6.5 Audit and Logging Requirements

Audit and logging provide visibility into system activities and security events.

#### Logging Requirements

| Requirement ID | Requirement | Priority | Implementation |
|----------------|------------|----------|----------------|
| L-001 | All HTTP requests shall be logged | High | nginx access log |
| L-002 | All errors shall be logged | High | nginx error log |
| L-003 | Authentication events shall be logged | High | Auth log module |
| L-004 | Logs shall be retained for 30 days minimum | Medium | Log rotation |
| L-005 | Logs shall be protected from modification | Medium | Permissions, append-only |

#### Logging Configuration

```nginx
# In nginx.conf
http {
    # Custom log format with more details
    log_format security '$remote_addr - $remote_user [$time_local] '
                         '"$request" $status $body_bytes_sent '
                         '"$http_referer" "$http_user_agent" '
                         '$request_time $upstream_response_time';
    
    # Access log
    access_log /var/log/nginx/access.log security;
    
    # Error log with warnings and above
    error_log /var/log/nginx/error.log warn;
    
    # ... rest of configuration
}
```

#### Log Rotation Configuration

```bash
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}
```

### 6.6 Data Protection Requirements

Data protection ensures appropriate handling of information throughout its lifecycle.

#### Data Protection Principles

| Principle | Requirement | Implementation |
|-----------|-------------|----------------|
| **Minimization** | Collect only necessary data | Static site, minimal data |
| **Purpose Limitation** | Use data only for stated purposes | Defined scope |
| **Storage Limitation** | Retain only as long as needed | Log rotation, backups |
| **Accuracy** | Keep data accurate and up-to-date | Version control |
| **Integrity** | Protect against unauthorized modification | Permissions, checksums |
| **Confidentiality** | Protect against unauthorized access | Access controls, encryption |

#### Data Handling Matrix

| Data Type | Collection | Storage | Access | Retention | Disposal |
|-----------|------------|---------|--------|-----------|----------|
| Access Logs | Automatic | Log files | Admin only | 30 days | Secure deletion |
| Error Logs | Automatic | Log files | Admin only | 30 days | Secure deletion |
| Configuration | Manual | Configuration files | Admin only | Indefinite | Secure deletion |
| Web Content | Manual | Web directory | Public | Indefinite | Standard deletion |
| Backups | Automated | Backup location | Admin only | 90 days | Standard deletion |

---

## 7. Compliance and Regulatory Considerations

### 7.1 Data Protection Regulations

While a personal development server may not be subject to all regulatory requirements, understanding these regulations builds good security practices.

#### GDPR (General Data Protection Regulation) - EU

| Requirement | Applicability | Status | Action Needed |
|-------------|---------------|--------|---------------|
| Lawful basis for processing | If collecting EU user data | Not applicable | N/A |
| Data subject rights | If processing personal data | Not applicable | N/A |
| Data breach notification | If processing personal data | Not applicable | N/A |
| Privacy by design | Good practice | Partial | Implement security controls |
| Data Protection Impact Assessment | High-risk processing | Not applicable | N/A |

**Key Takeaway**: Even for personal projects, following GDPR principles establishes good data handling practices.

#### CCPA (California Consumer Privacy Act) - US

| Requirement | Applicability | Status | Action Needed |
|-------------|---------------|--------|---------------|
| Right to know | If collecting CA resident data | Not applicable | N/A |
| Right to delete | If collecting personal data | Not applicable | N/A |
| Right to opt-out | If selling personal data | Not applicable | N/A |
| Privacy notice | Good practice | Not implemented | Consider privacy policy |

### 7.2 Industry Standards

#### CIS Benchmarks for nginx

The Center for Internet Security (CIS) provides security benchmarks for nginx.

| Control Area | CIS Recommendation | Current Status | Gap |
|--------------|-------------------|----------------|-----|
| **Version** | Use latest stable | Verify version | Update if needed |
| **User** | Run as non-privileged user | Check `user` directive | Verify configuration |
| **Server Tokens** | Disable version display | Default (enabled) | Need `server_tokens off;` |
| **Directory Listing** | Disable autoindex | Not configured | Need `autoindex off;` |
| **Error Pages** | Use custom error pages | Default | Need custom pages |
| **SSL/TLS** | Enable HTTPS | Not implemented | High priority gap |
| **Logging** | Enable access and error logging | Enabled | Compliant |
| **Rate Limiting** | Implement rate controls | Not implemented | Medium priority gap |

#### OWASP Security Guidelines

| OWASP Guideline | Applicability | Status | Action |
|-----------------|---------------|--------|--------|
| Input Validation | Low (static content) | N/A | N/A |
| Output Encoding | Low | N/A | N/A |
| Authentication | Medium | Not implemented | Implement for admin |
| Session Management | Low | N/A | N/A |
| Access Control | Medium | Basic | Implement properly |
| Cryptographic Storage | Medium | Not implemented | Implement SSL/TLS |
| Error Handling | Medium | Default | Custom error pages |
| Logging | Medium | Basic | Enhance logging |
| Communication Security | High | Not implemented | Implement HTTPS |

### 7.3 Best Practices Adherence

#### Security Best Practices Checklist

| Practice | Priority | Status | Notes |
|----------|----------|--------|-------|
| **Regular Updates** | High | Review needed | Schedule monthly |
| **Least Privilege Access** | High | Partial | Review permissions |
| **Network Segmentation** | Medium | N/A | Local environment |
| **Defense in Depth** | High | Partial | Multiple layers needed |
| **Security Monitoring** | Medium | Not implemented | Basic monitoring |
| **Incident Response Plan** | Medium | Not documented | Create plan |
| **Regular Backups** | High | Not implemented | Implement backups |
| **Configuration Hardening** | High | Partial | Continue hardening |
| **Security Headers** | Medium | Not implemented | Add headers |
| **SSL/TLS** | High | Not implemented | Implement HTTPS |

### 7.4 Compliance Gap Analysis

#### Gap Summary

| Control Area | Standard Requirement | Current State | Gap Severity | Remediation Priority |
|--------------|---------------------|---------------|--------------|---------------------|
| Encryption in Transit | SSL/TLS required | HTTP only | High | P1 |
| Access Control | Authentication required | No authentication | Medium | P2 |
| Version Disclosure | Hide server version | Version exposed | Medium | P3 |
| Rate Limiting | Implement controls | Not implemented | Medium | P3 |
| Security Headers | Recommended headers | Not implemented | Low | P4 |
| Monitoring | Active monitoring | Passive only | Low | P4 |
| Backups | Regular backups | Not implemented | Medium | P2 |

#### Compliance Scorecard

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPLIANCE SCORECARD                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Category                  Compliance    Target      Gap        │
│  ─────────────────────────────────────────────────────────────  │
│  Network Security              40%         80%        40%       │
│  Access Control                20%         80%        60%       │
│  Encryption                    0%          80%        80%       │
│  Logging & Monitoring          60%         80%        20%       │
│  Configuration Management      50%         80%        30%       │
│  ─────────────────────────────────────────────────────────────  │
│  OVERALL COMPLIANCE            34%         80%        46%       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Attack Scenarios and Use Cases

### 8.1 Detailed Attack Scenarios

Understanding potential attacks helps design appropriate defenses.

#### Scenario 1: Network-Based Attack on Unencrypted Traffic

**Attack Description**: An attacker on the same local network intercepts HTTP traffic between the browser and the server.

**Attack Chain**:
```
┌─────────────────────────────────────────────────────────────────┐
│                    ATTACK CHAIN: Man-in-the-Middle              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: Reconnaissance                                         │
│  ┌─────────┐                                                    │
│  │Attacker │──► Scan network for open ports                    │
│  │         │──► Discover nginx on port 8080                    │
│  │         │──► Identify HTTP (not HTTPS)                      │
│  └─────────┘                                                    │
│                                                                 │
│  Step 2: Positioning                                            │
│  ┌─────────┐                                                    │
│  │Attacker │──► Use ARP spoofing or rogue AP                   │
│  │         │──► Position between user and server               │
│  │         │──► Intercept network traffic                      │
│  └─────────┘                                                    │
│                                                                 │
│  Step 3: Exploitation                                           │
│  ┌─────────┐                                                    │
│  │Attacker │──► Capture all HTTP traffic                       │
│  │         │──► Extract any sensitive data in requests         │
│  │         │──► Potentially inject malicious content           │
│  └─────────┘                                                    │
│                                                                 │
│  Step 4: Impact                                                 │
│  ┌─────────┐                                                    │
│  │Result   │──► Privacy compromise                             │
│  │         │──► Potential credential theft                     │
│  │         │──► Content manipulation                           │
│  └─────────┘                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Mitigation**:
1. Implement SSL/TLS encryption (HTTPS)
2. Use HSTS headers to enforce HTTPS
3. Avoid accessing sensitive content on shared networks
4. Use VPN for additional encryption layer

**Risk Assessment**:
- Likelihood: Medium-High (on shared networks)
- Impact: Medium (depends on data sensitivity)
- Risk Score: 9-12 (Medium-High)

#### Scenario 2: Denial of Service Attack

**Attack Description**: An attacker floods the server with requests, causing it to become unavailable.

**Attack Chain**:
```
┌─────────────────────────────────────────────────────────────────┐
│                    ATTACK CHAIN: DoS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: Target Identification                                  │
│  ┌─────────┐                                                    │
│  │Attacker │──► Discover web server on port 8080               │
│  │         │──► Assess server resources                         │
│  │         │──► Identify lack of rate limiting                  │
│  └─────────┘                                                    │
│                                                                 │
│  Step 2: Attack Execution                                       │
│  ┌─────────┐                                                    │
│  │Attacker │──► Launch flood of HTTP requests                   │
│  │         │──► Exceed server connection limits                 │
│  │         │──► Consume available bandwidth                     │
│  └─────────┘                                                    │
│                                                                 │
│  Step 3: Service Impact                                         │
│  ┌─────────┐                                                    │
│  │Server   │──► Worker processes exhausted                      │
│  │         │──► Memory/CPU resources depleted                   │
│  │         │──► Legitimate requests fail                        │
│  └─────────┘                                                    │
│                                                                 │
│  Step 4: Result                                                 │
│  ┌─────────┐                                                    │
│  │Outcome  │──► Service unavailable                             │
│  │         │──► User unable to access portfolio                 │
│  │         │──► Recovery requires manual intervention           │
│  └─────────┘                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Mitigation**:
```nginx
# Rate limiting configuration
http {
    limit_req_zone $binary_remote_addr zone=req_limit:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;
    
    server {
        location / {
            limit_req zone=req_limit burst=20 nodelay;
            limit_conn conn_limit 10;
            # ... rest of configuration
        }
    }
}
```

**Risk Assessment**:
- Likelihood: Low (targeted attack)
- Impact: Medium (service disruption)
- Risk Score: 6 (Medium)

#### Scenario 3: Information Disclosure Leading to Attack

**Attack Description**: An attacker uses server version information to identify and exploit known vulnerabilities.

**Attack Chain**:
```
┌─────────────────────────────────────────────────────────────────┐
│              ATTACK CHAIN: Version-Based Attack                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: Reconnaissance                                         │
│  ┌─────────┐                                                    │
│  │Attacker │──► Send HTTP request to server                     │
│  │         │──► Examine response headers                        │
│  │         │──► Extract: Server: nginx/1.18.0                   │
│  └─────────┘                                                    │
│                                                                 │
│  Step 2: Vulnerability Research                                 │
│  ┌─────────┐                                                    │
│  │Attacker │──► Search CVE database for nginx 1.18.0            │
│  │         │──► Identify known vulnerabilities                   │
│  │         │──► Find available exploit code                      │
│  └─────────┘                                                    │
│                                                                 │
│  Step 3: Exploit Selection                                      │
│  ┌─────────┐                                                    │
│  │Attacker │──► Select appropriate exploit                      │
│  │         │──► Customize for target environment                │
│  │         │──► Prepare attack payload                          │
│  └─────────┘                                                    │
│                                                                 │
│  Step 4: Attack Execution                                       │
│  ┌─────────┐                                                    │
│  │Attacker │──► Execute exploit against server                  │
│  │         │──► Gain unauthorized access                        │
│  │         │──► Achieve attack objective                        │
│  └─────────┘                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Mitigation**:
```nginx
# Hide server version
http {
    server_tokens off;
    # ... rest of configuration
}
```

**Risk Assessment**:
- Likelihood: Low-Medium
- Impact: Medium-High (depends on vulnerabilities)
- Risk Score: 6-8 (Medium)

### 8.2 Attack Trees

Attack trees provide a structured way to analyze potential attack paths.

#### Attack Tree: Unauthorized Access to Web Server

```
GOAL: Unauthorized Access to Web Server
│
├── 1. Network-Based Attack
│   ├── 1.1 Exploit Service Vulnerability
│   │   ├── 1.1.1 Known CVE exploitation [AND]
│   │   │   ├── Discover server version
│   │   │   ├── Find matching CVE
│   │   │   └── Execute exploit
│   │   └── 1.1.2 Zero-day exploit [OR]
│   │       └── Obtain/acquire zero-day
│   ├── 1.2 Man-in-the-Middle Attack [AND]
│   │   ├── Position on network path
│   │   └── Intercept/modify traffic
│   └── 1.3 DoS Attack [OR]
│       ├── Resource exhaustion
│       └── Bandwidth saturation
│
├── 2. Configuration Exploitation
│   ├── 2.1 Directory Traversal [AND]
│   │   ├── Discover vulnerability
│   │   └── Craft traversal path
│   ├── 2.2 Information Disclosure [OR]
│   │   ├── Server version exposure
│   │   ├── Directory listing enabled
│   │   └── Error message leakage
│   └── 2.3 Default Credentials [OR]
│       └── Try default passwords
│
├── 3. Operating System Attack
│   ├── 3.1 Privilege Escalation [AND]
│   │   ├── Gain initial access
│   │   └── Exploit OS vulnerability
│   └── 3.2 Service Exploitation [OR]
│       ├── SSH brute force
│       └── Other service exploit
│
└── 4. Physical/Local Access
    ├── 4.1 Direct Hardware Access [AND]
    │   ├── Physical access to laptop
    │   └── Bypass OS security
    └── 4.2 Insider Threat [OR]
        └── Authorized user misuse
```

#### Attack Tree Analysis

| Attack Path | Feasibility | Current Protection | Required Mitigation |
|-------------|-------------|-------------------|---------------------|
| 1.1.1 CVE Exploitation | Medium | Version visible | Hide version, update |
| 1.2 MITM | High (shared network) | None | Implement HTTPS |
| 1.3 DoS | Low | None | Rate limiting |
| 2.1 Directory Traversal | Low | nginx protection | Verify configuration |
| 2.2 Info Disclosure | Medium | Partial | Hide version, custom errors |
| 3.1 Privilege Escalation | Low | User separation | Keep updated |
| 4.1 Physical Access | Low | Screen lock | Disk encryption |

### 8.3 Kill Chain Analysis

The Cyber Kill Chain model describes the stages of a cyber attack.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CYBER KILL CHAIN                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. RECONNAISSANCE                                                      │
│     │ Attacker discovers target                                        │
│     │ Method: Network scanning, port discovery                         │
│     │ Target: Port 8080, nginx server                                  │
│     ▼                                                                  │
│  2. WEAPONIZATION                                                       │
│     │ Attacker prepares exploit                                        │
│     │ Method: Identify vulnerabilities, prepare tools                  │
│     │ Relevance: Low (static site, few attack surfaces)                │
│     ▼                                                                  │
│  3. DELIVERY                                                            │
│     │ Attacker delivers exploit                                        │
│     │ Method: HTTP requests, network packets                           │
│     │ Detection: Access logs, network monitoring                       │
│     ▼                                                                  │
│  4. EXPLOITATION                                                        │
│     │ Exploit triggers vulnerability                                   │
│     │ Method: CVE exploit, configuration weakness                      │
│     │ Protection: Hardening, updates                                   │
│     ▼                                                                  │
│  5. INSTALLATION                                                        │
│     │ Malware or backdoor installed                                    │
│     │ Method: File upload, configuration change                        │
│     │ Prevention: File permissions, integrity monitoring               │
│     ▼                                                                  │
│  6. COMMAND & CONTROL                                                   │
│     │ Attacker establishes control                                     │
│     │ Method: Reverse shell, remote access                             │
│     │ Detection: Network monitoring, egress filtering                  │
│     ▼                                                                  │
│  7. ACTIONS ON OBJECTIVES                                              │
│     │ Attacker achieves goal                                           │
│     │ Goals: Data theft, service disruption, resource abuse            │
│     │ Impact: Varies by objective                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Kill Chain Mitigation Points

| Stage | Detection Opportunity | Prevention Opportunity |
|-------|----------------------|----------------------|
| Reconnaissance | Port scan detection, log analysis | Firewall rules, service hiding |
| Weaponization | Threat intelligence | Not applicable (attacker-side) |
| Delivery | Request monitoring, IDS | Firewalls, filtering |
| Exploitation | Error logs, anomaly detection | Patching, hardening |
| Installation | File integrity monitoring | Permissions, write protection |
| C2 | Network analysis, DNS monitoring | Egress filtering, network segmentation |
| Actions | Activity monitoring | Access controls, encryption |

### 8.4 Real-World Examples

#### Example 1: nginx Version Disclosure Leading to Attack

**Case Study**: In 2021, CVE-2021-23017 (a critical DNS resolver vulnerability) affected nginx versions before 1.21.0. Attackers who could identify the nginx version through server headers could determine if the server was vulnerable.

**Lessons Learned**:
1. Always hide server version information
2. Keep software updated with security patches
3. Monitor CVE databases for relevant vulnerabilities
4. Implement defense in depth

**Applicable Mitigations**:
```nginx
# Hide server version
server_tokens off;

# Keep nginx updated
# sudo apt update && sudo apt upgrade nginx
```

#### Example 2: Unencrypted Credentials on Public WiFi

**Case Study**: A developer accessed their server over HTTP on a public WiFi network. An attacker using a packet capture tool intercepted the session, including authentication credentials.

**Lessons Learned**:
1. Never transmit credentials over unencrypted connections
2. Always use HTTPS, especially on shared networks
3. Consider VPN for additional protection
4. Be aware of network security on public WiFi

**Applicable Mitigations**:
- Implement SSL/TLS for all connections
- Use HSTS to enforce HTTPS
- Avoid accessing sensitive data on public networks
- Use VPN for additional encryption

#### Example 3: Successful DoS Due to Missing Rate Limiting

**Case Study**: A small website was targeted by a basic DoS attack. Without rate limiting, the attacker was able to exhaust server resources with a simple script, making the site unavailable.

**Lessons Learned**:
1. Implement rate limiting to prevent resource exhaustion
2. Monitor server resources for unusual activity
3. Have a response plan for availability incidents
4. Consider connection limits

**Applicable Mitigations**:
```nginx
# Rate limiting
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=addr:10m;

server {
    location / {
        limit_req zone=one burst=5;
        limit_conn addr 10;
    }
}
```

---

## 9. Security Objectives and Success Criteria

### 9.1 Primary Security Objectives

Security objectives define the goals the security program aims to achieve.

#### CIA Triad Objectives

| Objective | Goal Statement | Measurable Outcome |
|-----------|---------------|-------------------|
| **Confidentiality** | Protect server configuration and log files from unauthorized access | No unauthorized access incidents; all sensitive files properly permissioned |
| **Integrity** | Ensure web content and configuration remain unaltered except by authorized changes | File integrity checks pass; all changes logged |
| **Availability** | Maintain server availability for intended usage periods | 99% uptime; automatic recovery from failures |

#### Extended Security Objectives

| Objective | Goal Statement | Priority |
|-----------|---------------|----------|
| **Authentication** | Implement secure authentication for administrative access | High |
| **Authorization** | Apply principle of least privilege to all access | High |
| **Auditability** | Maintain comprehensive logs for all security-relevant events | Medium |
| **Non-repudiation** | Ensure actions can be attributed to specific users | Medium |
| **Defense in Depth** | Implement multiple layers of security controls | Medium |

#### Security Objective Mapping

```
┌─────────────────────────────────────────────────────────────────────┐
│                 SECURITY OBJECTIVES MAPPING                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  PRIMARY OBJECTIVES              SUPPORTING CONTROLS                │
│  ─────────────────────           ─────────────────────              │
│                                                                     │
│  Confidentiality ────────────────► File Permissions                 │
│                               ────► Encryption (SSL/TLS)            │
│                               ────► Access Controls                 │
│                               ────► Network Segmentation            │
│                                                                     │
│  Integrity ──────────────────────► File Permissions                 │
│                              ────► Version Control                  │
│                              ────► Integrity Monitoring             │
│                              ────► Backup Verification              │
│                                                                     │
│  Availability ───────────────────► Service Monitoring               │
│                              ────► Automatic Restarts               │
│                              ────► Rate Limiting                    │
│                              ────► Backup & Recovery                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 9.2 Measurable Success Criteria

Each security objective should have measurable success criteria.

#### Success Criteria Matrix

| Objective | Success Criterion | Measurement Method | Target | Current |
|-----------|------------------|-------------------|--------|---------|
| **Confidentiality** | | | | |
| C-1 | All configuration files protected | Permission audit | 100% | TBD |
| C-2 | SSL/TLS implemented | Configuration check | Complete | Not started |
| C-3 | Version info hidden | Header check | Hidden | Visible |
| **Integrity** | | | | |
| I-1 | All changes tracked | Version control check | 100% | Partial |
| I-2 | Integrity verified | Checksum validation | Pass | Not implemented |
| I-3 | No unauthorized changes | Audit log review | Zero | No incidents |
| **Availability** | | | | |
| A-1 | Service auto-restarts | Configuration check | Configured | To verify |
| A-2 | 99% uptime | Monitoring data | 99% | TBD |
| A-3 | Recovery within RTO | Drill results | < 4 hours | Not tested |
| **Authentication** | | | | |
| AU-1 | Admin access requires auth | Configuration check | Required | Not implemented |
| AU-2 | Strong password policy | Policy enforcement | Enforced | N/A |
| AU-3 | Failed attempts limited | Rate limiting check | Limited | Not implemented |

#### Key Performance Indicators (KPIs)

| KPI | Description | Calculation | Target | Reporting |
|-----|-------------|-------------|--------|-----------|
| **Patch Compliance** | % of systems patched | (Patched / Total) × 100 | 95%+ | Monthly |
| **Configuration Compliance** | % of configs hardened | (Compliant / Total) × 100 | 90%+ | Quarterly |
| **Availability** | System uptime | (Uptime / Total time) × 100 | 99% | Monthly |
| **Security Incidents** | Number of incidents | Count | 0 | Ongoing |
| **Mean Time to Recovery** | Recovery time | Average hours | < 4 hours | Per incident |

### 9.3 Security Metrics and KPIs

#### Operational Metrics

| Metric | Collection Method | Frequency | Threshold | Action if Exceeded |
|--------|------------------|-----------|-----------|-------------------|
| **Request Rate** | nginx logs | Real-time | > 100 req/sec | Alert, rate limit |
| **Error Rate** | nginx logs | Real-time | > 5% errors | Alert, investigate |
| **CPU Usage** | System monitoring | Real-time | > 80% | Alert, investigate |
| **Memory Usage** | System monitoring | Real-time | > 80% | Alert, investigate |
| **Disk Usage** | System monitoring | Daily | > 80% | Alert, cleanup |
| **Failed Logins** | Auth logs | Real-time | > 5 in 5 min | Alert, rate limit |

#### Security Metrics Dashboard

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SECURITY METRICS DASHBOARD                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────┐  ┌─────────────────────┐                  │
│  │ AVAILABILITY        │  │ PATCH STATUS        │                  │
│  │                     │  │                     │                  │
│  │   Target: 99%       │  │   Target: 95%       │                  │
│  │   Current: TBD      │  │   Current: TBD      │                  │
│  │                     │  │                     │                  │
│  │   [████████░░] TBD  │  │   [████████░░] TBD  │                  │
│  └─────────────────────┘  └─────────────────────┘                  │
│                                                                     │
│  ┌─────────────────────┐  ┌─────────────────────┐                  │
│  │ SECURITY INCIDENTS  │  │ CONFIG COMPLIANCE   │                  │
│  │                     │  │                     │                  │
│  │   Target: 0         │  │   Target: 90%       │                  │
│  │   Current: 0        │  │   Current: ~50%     │                  │
│  │                     │  │                     │                  │
│  │   [██████████] ✓    │  │   [█████░░░░░] 50%  │                  │
│  └─────────────────────┘  └─────────────────────┘                  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ OPEN SECURITY ITEMS                                         │   │
│  │ ───────────────────────────────────────────────────────────  │   │
│  │ [HIGH] Implement SSL/TLS                                    │   │
│  │ [HIGH] Configure Firewall                                   │   │
│  │ [MED] Implement Authentication                              │   │
│  │ [MED] Add Rate Limiting                                     │   │
│  │ [LOW] Add Security Headers                                  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Trend Analysis Metrics

| Metric | Week 1 | Week 2 | Week 3 | Week 4 | Trend |
|--------|--------|--------|--------|--------|-------|
| Total Requests | TBD | TBD | TBD | TBD | - |
| Error Rate | TBD | TBD | TBD | TBD | - |
| Blocked Requests | TBD | TBD | TBD | TBD | - |
| Failed Auth Attempts | TBD | TBD | TBD | TBD | - |
| System Alerts | TBD | TBD | TBD | TBD | - |

### 9.4 Security Maturity Model

The security maturity model helps assess the current state and plan improvements.

#### Maturity Levels

| Level | Name | Description | Characteristics |
|-------|------|-------------|-----------------|
| 1 | Initial | Ad-hoc security | Reactive, minimal controls |
| 2 | Developing | Basic security | Some controls, inconsistent |
| 3 | Defined | Standardized security | Documented processes, consistent |
| 4 | Managed | Measured security | Metrics, monitoring, improvement |
| 5 | Optimized | Continuous improvement | Automated, proactive, integrated |

#### Current Maturity Assessment

| Domain | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Current |
|--------|---------|---------|---------|---------|---------|---------|
| **Access Control** | ✓ | Partial | - | - | - | 1.5 |
| **Network Security** | ✓ | Partial | - | - | - | 1.5 |
| **Encryption** | - | - | - | - | - | 0 |
| **Monitoring** | ✓ | Partial | - | - | - | 1.5 |
| **Incident Response** | ✓ | - | - | - | - | 1.0 |
| **Configuration Mgmt** | ✓ | ✓ | Partial | - | - | 2.5 |
| **Patch Management** | ✓ | Partial | - | - | - | 1.5 |
| **Backup & Recovery** | - | - | - | - | - | 0 |
| **OVERALL** | | | | | | **1.3** |

#### Maturity Improvement Roadmap

```
CURRENT STATE (Level 1.3)
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│ SHORT-TERM GOALS (3 months) - Reach Level 2.5                       │
├─────────────────────────────────────────────────────────────────────┤
│ □ Implement basic firewall rules                                    │
│ □ Enable SSL/TLS encryption                                         │
│ □ Implement authentication                                          │
│ □ Establish backup procedures                                       │
│ □ Document security configurations                                  │
└─────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│ MEDIUM-TERM GOALS (6 months) - Reach Level 3.5                      │
├─────────────────────────────────────────────────────────────────────┤
│ □ Implement comprehensive logging                                   │
│ □ Add security monitoring                                           │
│ □ Establish incident response procedures                            │
│ □ Implement integrity monitoring                                    │
│ □ Regular security assessments                                      │
└─────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│ LONG-TERM GOALS (12 months) - Reach Level 4.0                       │
├─────────────────────────────────────────────────────────────────────┤
│ □ Automated security monitoring                                     │
│ □ Security metrics and reporting                                    │
│ □ Regular penetration testing                                       │
│ □ Continuous improvement process                                    │
│ □ Security awareness training                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 10. Constraints and Assumptions

### 10.1 Technical Constraints

Technical constraints limit the available security solutions.

| Constraint | Description | Impact on Security |
|------------|-------------|-------------------|
| **Single Server** | All services on one machine | Limited segmentation options |
| **Consumer Hardware** | Laptop not designed for server use | Limited redundancy, performance |
| **Dynamic IP** | IP address may change | Affects access controls, DNS |
| **Port Restrictions** | Cannot use ports < 1024 without root | Using port 8080 instead of 80 |
| **Limited Storage** | Laptop storage shared with other uses | Limited log retention, backup space |
| **Battery Power** | May not be always on | Availability constraints |
| **Consumer Network** | Home network, not data center | Limited network controls |

#### Technical Constraint Mitigation

| Constraint | Mitigation Strategy |
|------------|-------------------|
| Single Server | Strict service isolation, minimal services |
| Consumer Hardware | Regular backups, monitoring |
| Dynamic IP | Dynamic DNS, or IP-based restrictions |
| Port Restrictions | Use port 8080, configure as needed |
| Limited Storage | Log rotation, remote backup |
| Battery Power | Ensure power connected for critical periods |
| Consumer Network | Firewall, minimal exposure |

### 10.2 Resource Constraints

Resource constraints affect the ability to implement security measures.

| Resource | Constraint | Impact |
|----------|------------|--------|
| **Time** | Limited time for security management | Prioritize high-impact, low-effort controls |
| **Budget** | No budget for security tools | Use open-source tools and native features |
| **Expertise** | Beginner level server management | Focus on learning and simple solutions |
| **Personnel** | Single person managing everything | Automation and documentation essential |

#### Resource Constraint Mitigation

```
┌─────────────────────────────────────────────────────────────────────┐
│               RESOURCE CONSTRAINT MITIGATION                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  TIME CONSTRAINT                                                    │
│  ────────────────                                                   │
│  Mitigation:                                                        │
│  • Prioritize security controls by impact/effort ratio             │
│  • Automate repetitive tasks                                        │
│  • Schedule regular security review time                           │
│  • Use checklists to streamline processes                          │
│                                                                     │
│  BUDGET CONSTRAINT                                                  │
│  ─────────────────                                                  │
│  Mitigation:                                                        │
│  • Leverage open-source security tools                             │
│  • Use built-in OS and nginx security features                     │
│  • Community resources and documentation                           │
│  • Free tier cloud services for monitoring (optional)              │
│                                                                     │
│  EXPERTISE CONSTRAINT                                               │
│  ─────────────────────                                              │
│  Mitigation:                                                        │
│  • Focus on learning fundamentals                                  │
│  • Use well-documented, standard solutions                         │
│  • Community forums and Q&A sites                                  │
│  • Document everything for future reference                        │
│                                                                     │
│  PERSONNEL CONSTRAINT                                               │
│  ────────────────────                                               │
│  Mitigation:                                                        │
│  • Automate where possible                                         │
│  • Clear documentation and runbooks                                │
│  • Simple, maintainable configurations                             │
│  • Schedule regular maintenance                                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 10.3 Skill Level Constraints

The user is a beginner learning server management, which affects security implementation.

#### Skill Level Assessment

| Area | Current Level | Required Level | Gap | Mitigation |
|------|---------------|----------------|-----|------------|
| Linux Administration | Beginner | Intermediate | Medium | Learning resources, documentation |
| nginx Configuration | Beginner | Intermediate | Medium | Tutorials, practice |
| Network Security | Beginner | Intermediate | Medium | Study guides, simple configs |
| Security Concepts | Beginner | Basic | Small | This document, learning materials |
| Scripting/Automation | Beginner | Basic | Small | Learn bash basics |

#### Learning Path for Security Skills

**Phase 1: Fundamentals (Current)**
- Understand basic security concepts
- Learn nginx configuration basics
- Implement basic security measures
- Document everything learned

**Phase 2: Intermediate (3-6 months)**
- Implement SSL/TLS certificates
- Configure firewalls properly
- Set up monitoring and alerting
- Learn incident response basics

**Phase 3: Advanced (6-12 months)**
- Implement comprehensive logging
- Set up integrity monitoring
- Develop automation scripts
- Conduct security assessments

### 10.4 Environmental Assumptions

Assumptions about the environment that affect security planning.

| Assumption | Basis | Risk if Incorrect |
|------------|-------|-------------------|
| Single user access | Personal development server | Unauthorized access if shared |
| No sensitive data | Personal portfolio only | Impact higher if sensitive data exists |
| Local network trusted | Home network environment | Attack from within network |
| No public exposure | Development environment | External attacks if exposed |
| Physical security adequate | Personal laptop, home | Theft or tampering risk |
| Regular updates possible | Standard Linux distribution | Vulnerabilities if delayed |

#### Assumption Validation Checklist

- [ ] Verify no other users have access to the laptop
- [ ] Confirm no sensitive data on the server
- [ ] Assess network environment security
- [ ] Verify server is not exposed to internet
- [ ] Evaluate physical security of laptop
- [ ] Confirm ability to apply updates

### 10.5 Security Assumptions

Assumptions specific to security posture.

| Assumption | Basis | Validation Required |
|------------|-------|-------------------|
| Default nginx configuration is reasonably secure | nginx reputation | Verify with security scan |
| No targeted attacks expected | Personal server, low value | Monitor for unusual activity |
| Local network is reasonably secure | Home network | Assess network security |
| SSL certificates can be obtained | Let's Encrypt, self-signed | Plan implementation |
| Firewall configuration is manageable | UFW simplicity | Test configuration |

---

## 11. Stakeholder Analysis

### 11.1 Who Is Affected

Identifying stakeholders helps understand the impact of security decisions.

#### Stakeholder Identification

| Stakeholder | Role | Interest | Impact Level |
|-------------|------|----------|--------------|
| **User/Owner** | System administrator, developer | Full control, security implementation | High |
| **Family Members** | Co-habitants with network access | Potential indirect access | Medium |
| **ISP** | Internet service provider | Network connectivity | Low |
| **Website Visitors** | Portfolio viewers | Access to content | Medium |
| **Potential Employers** | Portfolio reviewers | View hosted content | Medium |

#### Stakeholder Impact Matrix

| Stakeholder | Security Incident Impact | Mitigation Benefit |
|-------------|-------------------------|-------------------|
| **User/Owner** | High - Data loss, reputation damage | Full benefit of all security measures |
| **Family Members** | Low - Possible network impact | Indirect benefit from secure network |
| **ISP** | Minimal - Terms of service concerns | Compliance with acceptable use |
| **Website Visitors** | Low - Content unavailable during incident | Reliable access to content |
| **Potential Employers** | Low-Medium - Portfolio unavailable | Professional presentation maintained |

### 11.2 Responsibilities Matrix

The RACI matrix defines responsibilities for security activities.

| Activity | User/Owner | Family | ISP | Visitors |
|----------|-----------|--------|-----|----------|
| **Security Policy Definition** | R/A | I | - | - |
| **System Hardening** | R/A | - | - | - |
| **Firewall Configuration** | R/A | - | - | - |
| **SSL/TLS Implementation** | R/A | - | - | - |
| **Monitoring and Alerting** | R/A | - | - | - |
| **Incident Response** | R/A | I | - | - |
| **Backup and Recovery** | R/A | - | - | - |
| **Security Updates** | R/A | - | - | - |
| **Log Review** | R/A | - | - | - |
| **Security Awareness** | R/A | I | - | - |

**Legend:**
- **R** = Responsible (does the work)
- **A** = Accountable (final authority)
- **C** = Consulted (provides input)
- **I** = Informed (kept updated)

#### Responsibility Details

**User/Owner Responsibilities:**
1. Define and maintain security policies
2. Implement security controls
3. Monitor system for security events
4. Respond to security incidents
5. Maintain backups and recovery capability
6. Keep systems updated
7. Document security configurations

**Family Member Responsibilities:**
1. Report any unusual system behavior
2. Follow basic security practices (don't share passwords, etc.)
3. Be aware of network security basics

### 11.3 Communication Requirements

Effective security requires clear communication channels.

#### Communication Matrix

| Event | Audience | Method | Frequency | Owner |
|-------|----------|--------|-----------|-------|
| Security Policy Changes | User | Document update | As needed | User |
| Security Incidents | User | Log/alert | Immediate | System/User |
| Scheduled Maintenance | User | Calendar | Planned | User |
| System Updates | User | Notification | Weekly check | User |
| Backup Status | User | Log/email | Daily/Weekly | System |

#### Communication Procedures

```
┌─────────────────────────────────────────────────────────────────────┐
│                 COMMUNICATION PROCEDURES                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INCIDENT COMMUNICATION                                            │
│  ────────────────────────                                          │
│  1. Identify incident type and severity                           │
│  2. Document incident details                                       │
│  3. Assess impact and required actions                             │
│  4. Execute response procedures                                    │
│  5. Document lessons learned                                       │
│                                                                     │
│  MAINTENANCE COMMUNICATION                                         │
│  ──────────────────────────                                        │
│  1. Schedule maintenance window                                    │
│  2. Document planned changes                                       │
│  3. Notify affected parties (if any)                               │
│  4. Execute maintenance                                            │
│  5. Verify system functionality                                    │
│  6. Document completed changes                                     │
│                                                                     │
│  ROUTINE REPORTING                                                 │
│  ────────────────────                                              │
│  • Weekly: Check security logs for anomalies                       │
│  • Monthly: Review security posture, apply updates                 │
│  • Quarterly: Comprehensive security review                        │
│  • Annually: Full security assessment and policy review            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.4 Stakeholder Sign-Off Process

Formal acknowledgment of security documentation ensures understanding and acceptance.

#### Sign-Off Requirements

| Document | Sign-Off Required | Method | Retention |
|----------|------------------|--------|-----------|
| Security Problem Statement | User acknowledgment | Document signature | Document lifetime |
| Security Policy | User acknowledgment | Document signature | Annual renewal |
| Incident Response Plan | User acknowledgment | Document signature | Annual renewal |
| Configuration Standards | User acknowledgment | Version control | Current version |

#### Sign-Off Procedure

1. **Document Review**: Stakeholder reviews the complete document
2. **Question Resolution**: Address any questions or concerns
3. **Modification**: Update document if changes are agreed
4. **Formal Acceptance**: Sign-off recorded with date and signature
5. **Distribution**: Finalized document distributed to relevant parties
6. **Retention**: Document stored with version control

#### Acknowledgment Template

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DOCUMENT ACKNOWLEDGMENT                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Document: Security Problem Statement                               │
│  Version: 1.0                                                       │
│  Date: ____________                                                 │
│                                                                     │
│  I acknowledge that I have reviewed this document and understand:   │
│  • The security risks identified                                   │
│  • The security requirements specified                             │
│  • My responsibilities for security                                │
│  • The constraints and assumptions documented                      │
│                                                                     │
│  Signature: _________________________                               │
│  Name: _____________________________                               │
│  Date: ____________________________                                │
│  Role: ____________________________                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 12. References and Standards

### 12.1 Industry Frameworks

Security frameworks provide structured approaches to security management.

#### NIST Cybersecurity Framework

The NIST Cybersecurity Framework provides a comprehensive approach to managing cybersecurity risk.

| Function | Description | Relevance |
|----------|-------------|-----------|
| **Identify** | Understand and manage risk | Asset inventory, risk assessment |
| **Protect** | Implement safeguards | Access control, encryption, training |
| **Detect** | Identify security events | Monitoring, logging |
| **Respond** | Take action on events | Incident response, communication |
| **Recover** | Restore capabilities | Recovery planning, improvements |

#### ISO 27001/27002

ISO 27001 is an international standard for information security management.

| Control Area | Relevance | Key Controls for Local Server |
|--------------|-----------|------------------------------|
| Information Security Policies | Medium | Define security policy |
| Organization of Information Security | Low | Single-person operation |
| Human Resource Security | Low | No employees |
| Asset Management | High | Asset inventory, classification |
| Access Control | High | User access management |
| Cryptography | High | Encryption implementation |
| Physical and Environmental Security | Medium | Physical security of laptop |
| Operations Security | High | Malware protection, backup |
| Communications Security | High | Network security, encryption |
| System Acquisition and Development | Medium | Secure configuration |
| Supplier Relationships | Low | No critical suppliers |
| Information Security Incident Management | Medium | Incident response procedures |
| Information Security Aspects of Business Continuity Management | Medium | Recovery procedures |
| Compliance | Medium | Regulatory awareness |

#### CIS Controls

The Center for Internet Security (CIS) provides prioritized security controls.

| CIS Control | Priority | Relevance | Implementation Status |
|-------------|----------|-----------|----------------------|
| Inventory and Control of Hardware Assets | 1 | High | Basic |
| Inventory and Control of Software Assets | 2 | High | Basic |
| Continuous Vulnerability Management | 3 | High | Not implemented |
| Controlled Use of Administrative Privileges | 4 | High | Single user |
| Secure Configuration for Hardware and Software | 5 | High | Partial |
| Maintenance, Monitoring, and Analysis of Audit Logs | 6 | Medium | Basic |
| Email and Web Browser Protections | 7 | Low | Not applicable |
| Malware Defenses | 8 | Medium | Basic |
| Limitation and Control of Network Ports | 9 | High | To implement |
| Recovery Planning | 10 | High | Not implemented |
| Secure Configuration for Network Devices | 11 | High | To implement |
| Boundary Defense | 12 | Medium | Firewall |
| Data Protection | 13 | High | To implement |
| Controlled Access Based on Need to Know | 14 | Low | Single user |
| Wireless Access Control | 15 | Medium | Home network |
| Account Monitoring and Control | 16 | Low | Single user |

### 12.2 Documentation References

#### Internal Documents

| Document | Location | Purpose |
|----------|----------|---------|
| Security Guide | docs/security.md | Security implementation guide |
| Tutorial | docs/tutorial.md | Beginner tutorial for nginx |
| Guide | docs/guide.md | Reference for nginx commands |
| Setup | docs/setup.md | Server setup instructions |

#### Project Files

| File | Location | Purpose |
|------|----------|---------|
| nginx Configuration | portfolio/nginx.conf | Server configuration |
| Web Content | portfolio/ | Portfolio files |

### 12.3 External Resources

#### Official Documentation

| Resource | URL | Description |
|----------|-----|-------------|
| nginx Documentation | https://nginx.org/en/docs/ | Official nginx documentation |
| nginx Security Advisories | https://nginx.org/en/security_advisories.html | Security vulnerability information |
| Ubuntu Security | https://ubuntu.com/security | Ubuntu security updates and guides |
| UFW Documentation | https://help.ubuntu.com/community/UFW | Firewall configuration guide |

#### Security Resources

| Resource | URL | Description |
|----------|-----|-------------|
| OWASP | https://owasp.org/ | Web application security |
| NIST CSF | https://www.nist.gov/cyberframework | Cybersecurity framework |
| CIS Benchmarks | https://www.cisecurity.org/cis-benchmarks/ | Security configuration guides |
| CVE Database | https://cve.mitre.org/ | Vulnerability database |

#### Learning Resources

| Resource | URL | Description |
|----------|-----|-------------|
| nginx Beginner's Guide | https://nginx.org/en/docs/beginners_guide.html | Official beginner guide |
| DigitalOcean Tutorials | https://www.digitalocean.com/community/tags/nginx | nginx tutorials |
| Linux Security | https://www.linux.com/training-tutorials/security/ | Linux security guides |

#### Tools and Utilities

| Tool | Purpose | URL |
|------|---------|-----|
| Nikto | Web server scanner | https://cirt.net/Nikto2 |
| Nmap | Network scanner | https://nmap.org/ |
| OWASP ZAP | Security scanner | https://www.zaproxy.org/ |
| Let's Encrypt | SSL certificates | https://letsencrypt.org/ |

---

## Appendices

### Appendix A: Security Checklist

Use this checklist to verify security implementation:

#### Immediate Actions (P1)
- [ ] Configure UFW firewall
- [ ] Close unnecessary ports
- [ ] Enable firewall to start on boot

#### Short-Term Actions (P2)
- [ ] Implement SSL/TLS (self-signed or Let's Encrypt)
- [ ] Implement basic authentication for admin access
- [ ] Configure automatic security updates
- [ ] Set up backup procedures

#### Medium-Term Actions (P3)
- [ ] Hide server version (`server_tokens off;`)
- [ ] Implement rate limiting
- [ ] Add security headers
- [ ] Set up log monitoring

#### Long-Term Actions (P4)
- [ ] Implement file integrity monitoring
- [ ] Develop incident response procedures
- [ ] Schedule regular security assessments
- [ ] Document all security configurations

### Appendix B: Quick Reference Commands

```bash
# Check nginx status
sudo systemctl status nginx

# Test nginx configuration
sudo nginx -t

# Reload nginx configuration
sudo systemctl reload nginx

# Check firewall status
sudo ufw status verbose

# View access logs
tail -f /var/log/nginx/access.log

# View error logs
tail -f /var/log/nginx/error.log

# Check open ports
sudo ss -tlnp

# Update system
sudo apt update && sudo apt upgrade

# Check nginx version
nginx -v
```

### Appendix C: Emergency Contacts and Procedures

#### Emergency Response Steps

1. **Identify**: Determine the nature of the security incident
2. **Contain**: Stop the spread (disconnect from network if needed)
3. **Eradicate**: Remove the threat
4. **Recover**: Restore normal operations
5. **Learn**: Document lessons learned

#### Key Emergency Commands

```bash
# Stop nginx immediately
sudo systemctl stop nginx

# Block all network access
sudo ufw deny all

# Check for suspicious processes
ps aux | grep -E "(nginx|apache)"

# Check network connections
sudo ss -tulpn

# Review recent logins
last -n 20
```

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Document Author | Security Team | _______________ | ________ |
| Technical Reviewer | Security Lead | _______________ | ________ |
| Document Owner | System Administrator | _______________ | ________ |

---

**Document End**

*This document should be reviewed and updated quarterly or when significant changes occur to the system or threat landscape.*
