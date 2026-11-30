# Apache-Deployment-Project

# Apache Web Server Deployment & Secure File Upload Portal

## Project Overview

Deployed and configured an Apache web server on Ubuntu Linux, hosting a custom internal website with HTTPS support and a PHP-based file upload portal.

The project focused on Linux server administration, web server configuration, TLS implementation, file permissions, and basic application security.

## Environment

| Component | Configuration |
|---|---|
| Server OS | Ubuntu Linux |
| Web Server | Apache 2.4 |
| Server-Side Language | PHP 8.5 |
| Client | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Domain | companyx.local |
| Server Hostname | test-serv |
| Server IP | 192.168.1.210 |
| DNS | Windows Server / Active Directory |

## Project Objectives

- Deploy and configure Apache on Ubuntu.
- Host a custom website using an Apache virtual host.
- Configure internal DNS resolution through Active Directory.
- Implement HTTPS using OpenSSL and a self-signed TLS certificate.
- Develop a PHP file upload portal.
- Implement file validation and access restrictions.
- Configure Linux ownership and permissions.
- Harden Apache configuration to restrict access to uploaded files.

## Implementation

### 1. Apache Web Server Deployment
- Installed Apache and configured it to start automatically.
- Created a custom website directory under `/var/www/companyx`.
- Configured an Apache virtual host for `web.companyx.local`.
- Disabled the default Apache site and enabled the custom virtual host.
- Created an Active Directory DNS A record pointing to the Ubuntu server.

### 2. HTTPS Configuration
- Enabled the Apache SSL module.
- Generated a self-signed certificate and private key using OpenSSL.
- Configured the certificate for the custom virtual host.
- Enabled HTTPS communication over TCP port 443.
- Verified website access through a Windows client.

### 3. PHP File Upload Portal
- Installed PHP and the Apache PHP module.
- Developed an HTML upload form and PHP upload handler.
- Implemented file extension and MIME-type validation.
- Enforced a 5 MB application-level upload limit.
- Generated randomized filenames to avoid relying on user-supplied filenames.
- Stored uploaded files outside the public website directory.

### 4. Linux Permissions & Apache Hardening
- Created a dedicated upload storage directory.
- Assigned ownership to the Apache service account (`www-data`).
- Applied directory permissions of `750`.
- Applied uploaded-file permissions of `640`.
- Configured Apache to deny direct web access to the upload storage directory.
- Disabled directory indexing and `.htaccess` overrides for the upload directory.

## Security Controls

| Control | Implementation |
|---|---|
| Encrypted communication | HTTPS / TLS |
| File validation | Extension and MIME-type checks |
| Upload size restriction | 5 MB |
| Filename protection | Randomized filenames |
| File access control | Linux permissions |
| Storage isolation | Upload directory outside DocumentRoot |
| Web access restriction | Apache `Require all denied` |
| Directory listing protection | `Options -Indexes` |
| Output handling | PHP `htmlspecialchars()` |

## Testing & Validation

| Test | Result |
|---|---|
| Website accessibility from Windows | Successful |
| HTTPS connectivity | Successful |
| Valid TXT file upload | Successful |
| Unsupported EXE upload | Rejected |
| 6 MB file upload | Rejected |
| Random filename generation | Verified |
| Linux file permissions | Verified |
| Apache configuration test | Syntax OK |
| Apache service restart | Successful |
| Upload functionality after hardening | Successful |
| Direct access to uploaded files | Not publicly accessible (404) |

## Skills Demonstrated

- Ubuntu Linux administration
- Apache HTTP Server configuration
- Apache virtual hosts
- DNS configuration and troubleshooting
- Active Directory DNS integration
- HTTPS and TLS certificates
- OpenSSL
- PHP fundamentals
- Linux file ownership and permissions
- Web application security fundamentals
- Service management and troubleshooting
- Log inspection and configuration validation

## Limitations & Future Improvements

This was a controlled home-lab deployment, not a production-ready application.

Potential improvements include:
- Implementing authenticated access to the upload portal.
- Adding malware scanning before accepting files.
- Implementing CSRF protection and upload rate limiting.
- Establishing certificate trust rather than relying on a self-signed certificate.
- Adding centralized logging and upload auditing.
- Further restricting uploaded file handling and execution.

## Project Outcome

Successfully deployed an internal Apache web server with HTTPS and a functional PHP file upload portal. Demonstrated the ability to configure Linux services, troubleshoot web server issues, implement file validation, manage permissions, and apply basic server hardening.
