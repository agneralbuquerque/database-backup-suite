# 📖 Installation Guide

This guide will help you install and configure the appropriate backup solution for your database system.

---

## 🎯 Choose Your Database System

Select the installation guide for your specific database:

- [SQL Server (MSSQL)](#sql-server-mssql)
- [MySQL / MariaDB](#mysql--mariadb)
- [PostgreSQL](#postgresql)
- [Proxmox VE](#proxmox-ve)

---

## 🔵 SQL Server (MSSQL)

### Prerequisites

- Windows Server 2012 or later
- SQL Server 2012 or later
- PowerShell 5.1 or later
- SQL Server PowerShell module
- 7-Zip (for compression)

### Installation Steps

1. **Clone the repository:**
   ```powershell
   git clone https://github.com/agneralbuquerque/mssql-backup-automation.git
   cd mssql-backup-automation
   ```

2. **Install SQL Server PowerShell module:**
   ```powershell
   Install-Module -Name SqlServer -Force
   ```

3. **Install 7-Zip:**
   - Download from: https://www.7-zip.org/
   - Or use Chocolatey: `choco install 7zip -y`

4. **Configure the script:**
   - Edit `backup_mssql.ps1`
   - Update configuration variables at the top

5. **Test the script:**
   ```powershell
   .\backup_mssql.ps1
   ```

6. **Schedule with Task Scheduler:**
   ```powershell
   # See full documentation in the repository
   ```

**Full Documentation:** https://github.com/agneralbuquerque/mssql-backup-automation

---

## 🟠 MySQL / MariaDB

### Prerequisites

- Linux (Ubuntu, Debian, CentOS, RHEL)
- MySQL 5.x or MariaDB
- Bash 4.0 or later
- mysqldump utility
- gzip (usually pre-installed)

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/agneralbuquerque/mysql-backup-automation.git
   cd mysql-backup-automation
   ```

2. **Install dependencies:**
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install mysql-client gzip -y

   # CentOS/RHEL
   sudo yum install mysql gzip -y
   ```

3. **Configure the script:**
   ```bash
   nano backup_mysql5.sh
   # Update configuration variables at the top
   ```

4. **Make executable:**
   ```bash
   chmod +x backup_mysql5.sh
   ```

5. **Test the script:**
   ```bash
   ./backup_mysql5.sh
   ```

6. **Schedule with cron:**
   ```bash
   crontab -e
   # Add: 0 2 * * * /path/to/backup_mysql5.sh
   ```

**Full Documentation:** https://github.com/agneralbuquerque/mysql-backup-automation

---

## 🟢 PostgreSQL

### Prerequisites

- Linux (Ubuntu, Debian, CentOS, RHEL)
- PostgreSQL 11 or later
- Bash 4.0 or later
- pg_dump utility
- gzip (usually pre-installed)

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/agneralbuquerque/postgresql-backup-automation.git
   cd postgresql-backup-automation
   ```

2. **Install dependencies:**
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install postgresql-client gzip -y

   # CentOS/RHEL
   sudo yum install postgresql gzip -y
   ```

3. **Configure the script:**
   ```bash
   # For PostgreSQL 11
   nano backup_postgresql11.sh

   # For PostgreSQL 13+
   nano backup_postgresql13.sh

   # Update configuration variables at the top
   ```

4. **Make executable:**
   ```bash
   chmod +x backup_postgresql*.sh
   ```

5. **Test the script:**
   ```bash
   ./backup_postgresql11.sh
   # or
   ./backup_postgresql13.sh
   ```

6. **Schedule with cron:**
   ```bash
   crontab -e
   # Add: 0 2 * * * /path/to/backup_postgresql11.sh
   ```

**Full Documentation:** https://github.com/agneralbuquerque/postgresql-backup-automation

---

## 🟣 Proxmox VE

### Prerequisites

- Proxmox VE 6.x, 7.x, or 8.x
- Bash 4.0 or later
- vzdump (included with Proxmox)
- Sufficient storage space

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/agneralbuquerque/proxmox-backup-automation.git
   cd proxmox-backup-automation
   ```

2. **Configure the script:**
   ```bash
   nano backup_proxmox.sh
   # Update configuration variables at the top
   ```

3. **Make executable:**
   ```bash
   chmod +x backup_proxmox.sh
   chmod +x cleanup_backup_errors.sh
   ```

4. **Test the script:**
   ```bash
   ./backup_proxmox.sh
   ```

5. **Schedule with cron:**
   ```bash
   crontab -e
   # Add: 0 2 * * * /path/to/backup_proxmox.sh
   ```

**Full Documentation:** https://github.com/agneralbuquerque/proxmox-backup-automation

---

## 🔧 Common Configuration

### Email Notifications

All scripts support email notifications. Configure SMTP settings:

**PowerShell (MSSQL):**
```powershell
$EmailFrom = "backup@yourdomain.com"
$EmailTo = "admin@yourdomain.com"
$SMTPServer = "smtp.gmail.com"
$SMTPPort = 587
$SMTPUsername = "your-email@gmail.com"
$SMTPPassword = "your-app-password"
```

**Bash (MySQL/PostgreSQL/Proxmox):**
```bash
EMAIL_FROM="backup@yourdomain.com"
EMAIL_TO="admin@yourdomain.com"
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"
```

### Zabbix Monitoring

All scripts include Zabbix integration. Configure:

**PowerShell (MSSQL):**
```powershell
$ZabbixServer = "zabbix.yourdomain.com"
$ZabbixHost = "sql-server-01"
$ZabbixKey = "backup.mssql.status"
```

**Bash (MySQL/PostgreSQL/Proxmox):**
```bash
ZABBIX_SERVER="zabbix.yourdomain.com"
ZABBIX_HOST="mysql-server-01"
ZABBIX_KEY="backup.mysql.status"
```

---

## 🔐 Security Considerations

1. **Credentials:**
   - Never commit credentials to Git
   - Use environment variables or secure vaults
   - Restrict file permissions: `chmod 600 backup_script.sh`

2. **Backup Encryption:**
   - Always use strong passwords for 7-Zip encryption
   - Store passwords securely (e.g., Azure Key Vault, HashiCorp Vault)

3. **File Permissions:**
   ```bash
   # Linux
   chmod 600 backup_script.sh
   chown root:root backup_script.sh

   # Windows
   # Use NTFS permissions to restrict access
   ```

4. **Network Security:**
   - Use secure protocols (SFTP, FTPS) for network transfers
   - Implement firewall rules
   - Use VPN for remote backups

---

## 🧪 Testing

Before scheduling automated backups:

1. **Test manually:**
   - Run the script manually
   - Verify backup files are created
   - Check log files for errors

2. **Test restoration:**
   - Restore from a test backup
   - Verify data integrity
   - Document restoration procedures

3. **Test monitoring:**
   - Verify email notifications
   - Check Zabbix integration
   - Test alert thresholds

---

## 📞 Support

If you encounter issues during installation:

1. Check the specific repository's documentation
2. Review the [Troubleshooting Guide](TROUBLESHOOTING.md)
3. Open an issue on the specific repository
4. Contact: agner@pinguiminformatica.com.br

---

## 🔄 Updates

To update your installation:

```bash
cd /path/to/repository
git pull origin main
```

Always review the CHANGELOG before updating.

---

**Next Steps:**
- [Configuration Guide](CONFIGURATION.md)
- [Monitoring Setup](MONITORING.md)
- [Troubleshooting](TROUBLESHOOTING.md)
