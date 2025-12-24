# Pull Request Notes

## Overview
Is repository ke liye sabhi pull requests ke notes yahan maintain kiye ja rahe hain.  
Har PR ka short summary, changes ka detail aur review status mention hovega.

---

## PR #12 – Add Multi-Domain SSL Support
- **Author:** Kahaf Sameer  
- **Date:** 2025-12-20  
- **Summary:** Nginx config update for multi-domain SSL certificates.  
- **Changes:**
  - Added `ssl_certificate` and `ssl_certificate_key` for each domain.
  - Updated `nginx.conf` with modular include files.
  - Fixed permission issues for `/etc/nginx/sites-enabled`.  
- **Review Notes:**
  - Ensure cert paths are valid before merge.
  - Test with `curl -I https://domain.com` for verification.
- **Status:** ✅ Approved & Merged

---

## PR #15 – MongoDB Migration Script
- **Author:** Kahaf Sameer  
- **Date:** 2025-12-22  
- **Summary:** Added automated migration script for MongoDB replica sets.  
- **Changes:**
  - Bash script for backup/restore.
  - Rollback plan documented in `MIGRATION.md`.
- **Review Notes:**
  - Test rollback on staging before production.
  - Add logging for error tracing.
- **Status:** ⏳ Pending Review

---

## PR #18 – Node.js Version Isolation
- **Author:** Kahaf Sameer  
- **Date:** 2025-12-23  
- **Summary:** Per-user Node.js version management using `nvm`.  
- **Changes:**
  - Added `.bashrc` automation for silent setup.
  - Configured background daemon for persistent processes.
- **Review Notes:**
  - Verify isolation between users.
  - Document version upgrade steps.
- **Status:** 🚧 In Progress

---

## Guidelines
- Har PR ke liye concise summary likho.  
- Review notes clear aur actionable hon.  
- Status update karna mandatory hai (In Progress / Pending Review / Approved & Merged).  
