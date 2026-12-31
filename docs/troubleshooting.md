# Troubleshooting Guide

## 1. Permission Denied

### Symptom

Permission denied error appears.

### Possible Cause

The current user does not have permission
to access the file or directory.

### Investigation

    ls -l filename

### Possible Solution

Check file permissions and ownership.

Use chmod or chown only when the required
permission change is understood.

---

## 2. Command Not Found

### Symptom

The terminal displays command not found.

### Possible Cause

The required software may not be installed
or the command may be misspelled.

### Investigation

    which COMMAND_NAME

### Possible Solution

Check the command spelling and install
the required software if necessary.

---

## 3. Service Not Running

### Symptom

The application service is not active.

### Possible Cause

The service may have failed to start
or its configuration may contain an error.

### Investigation

    sudo systemctl status SERVICE_NAME

### Log Check

    sudo journalctl -u SERVICE_NAME

### Possible Solution

Investigate the error before restarting
or changing the service configuration.

---

## 4. Website Not Accessible

### Symptom

The website does not open.

### Possible Cause

- Web server is not running.
- Network connectivity problem.
- Firewall restrictions.
- Application configuration problem.

### Investigation

    curl -I http://localhost

    sudo systemctl status nginx

### Possible Solution

Check the web server status, configuration,
network connectivity and logs.
