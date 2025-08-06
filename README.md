# Automated-Backup-and-Cloud-Sync-System
Daily Automatic Backup Routine System

# Automated Backup and Cloud Sync System

## Overview
This project backs up the `~/myproject` folder daily, compresses it, and uploads it to a cloud server using rsync. It logs the process and sends an email if anything fails.

## Setup

### 1. Dependencies
```bash
sudo apt install rsync tar mailutils openssh-client ufw
