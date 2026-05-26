# Secure Password Manager — Self-Hosted Bitwarden Implementation

## Overview
A complete implementation of a secure, enterprise-grade password management 
system using self-hosted Bitwarden (Vaultwarden) on Ubuntu 24.04 LTS with 
Docker containerization. Built as part of internship training at First Quadrant Labs.

**Author:** Vignesh S | First Quadrant Labs

## Tech Stack
- Platform: Ubuntu 24.04 LTS (VMware Virtual Machine)
- Deployment: Docker + Docker Compose (Vaultwarden)
- Encryption: AES-256 + Argon2id key derivation
- Proxy: Nginx/Caddy (Reverse Proxy with TLS)
- Monitoring: Admin console + ELK Stack (planned)

## What Was Implemented

### 🔐 Encryption & Key Management
- AES-256 vault encryption at rest
- Argon2id / PBKDF2 key derivation from master password
- HMAC integrity verification (tamper detection)
- Zero-knowledge model — server never sees plaintext
- TLS 1.2/1.3 encryption in transit

### 🔑 Authentication & Authorization
- Master password authentication
- TOTP-based Multi-Factor Authentication (MFA via FreeOTP/Authy)
- Role-Based Access Control (RBAC) — Admin, Standard, Restricted roles
- Session management with auto-timeout and replay attack protection
- Account lockout after failed login attempts

### 💾 Backup & Recovery
- AES-256 encrypted backup creation
- Cryptographic hash integrity verification before restore
- Zero-knowledge recovery (master password required)
- Secure directory storage with restricted permissions

### 🌐 Cross-Platform Integration
- Desktop client (Windows/Linux/macOS)
- Mobile application (Android/iOS)
- Browser extension (Chrome, Firefox, Edge)
- Offline vault access with re-sync on reconnect

### 📊 Monitoring & Logging
- Authentication event logging (success/failure)
- Vault access and admin action audit trails
- Real-time alerts for suspicious login behavior
- Privacy-compliant — no plaintext secrets in logs

## Security Standards Followed
- OWASP Password Storage Cheat Sheet
- NIST SP 800-63B (Digital Identity Guidelines)
- NIST SP 800-34 (Contingency Planning)
- NIST SP 800-92 (Log Management)

## Files
- `Secure_Password_Manager_Report.pdf` — Full implementation report

## Key Takeaways
- Client-side encryption ensures true zero-knowledge security
- MFA dramatically reduces unauthorized access risk
- RBAC enforces least-privilege across all user roles
- Encrypted backups maintain CIA triad even during recovery
