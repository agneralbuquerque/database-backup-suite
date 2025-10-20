# 🗄️ Database Backup Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/agneralbuquerque/database-backup-suite.svg)](https://github.com/agneralbuquerque/database-backup-suite/stargazers)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/agneralbuquerque/database-backup-suite/graphs/commit-activity)

> **Enterprise-grade automated backup solutions for multiple database systems with Zabbix monitoring integration**

A comprehensive collection of production-ready backup automation scripts for **SQL Server**, **MySQL**, **PostgreSQL**, and **Proxmox VE**. Each solution includes integrity verification, compression, email notifications, and Zabbix monitoring support.

---

## 🎯 Why Database Backup Suite?

- ✅ **Production-Ready** - Battle-tested scripts used in enterprise environments
- ✅ **Multi-Platform** - Support for Windows (PowerShell) and Linux (Bash)
- ✅ **Monitoring Integration** - Built-in Zabbix support for all solutions
- ✅ **Integrity Verification** - Automatic backup validation
- ✅ **Compression & Encryption** - 7-Zip with password protection
- ✅ **Email Notifications** - Detailed backup reports
- ✅ **Automatic Cleanup** - Configurable retention policies
- ✅ **Comprehensive Logging** - Detailed logs with timestamps

---

## 📦 Available Solutions

### 🔵 SQL Server (MSSQL)
**Repository:** [mssql-backup-automation](https://github.com/agneralbuquerque/mssql-backup-automation)

Automated backup solution for Microsoft SQL Server with PowerShell.

**Features:**
- Full database backups
- RESTORE VERIFYONLY integrity checks
- 7-Zip compression with encryption
- Network path support
- Zabbix monitoring integration

**Platform:** Windows Server 2012+ | SQL Server 2012+

[📖 Documentation](https://github.com/agneralbuquerque/mssql-backup-automation) | [⬇️ Download](https://github.com/agneralbuquerque/mssql-backup-automation/releases)

---

### 🟠 MySQL / MariaDB
**Repository:** [mysql-backup-automation](https://github.com/agneralbuquerque/mysql-backup-automation)

Automated backup solution for MySQL 5.x and MariaDB with Bash.

**Features:**
- mysqldump with compression
- Automatic table optimization
- Multiple database support
- Zabbix monitoring integration
- Email notifications

**Platform:** Linux (Ubuntu, Debian, CentOS, RHEL) | MySQL 5.x / MariaDB

[📖 Documentation](https://github.com/agneralbuquerque/mysql-backup-automation) | [⬇️ Download](https://github.com/agneralbuquerque/mysql-backup-automation/releases)

---

### 🟢 PostgreSQL
**Repository:** [postgresql-backup-automation](https://github.com/agneralbuquerque/postgresql-backup-automation)

Automated backup solution for PostgreSQL 11+ with Bash.

**Features:**
- pg_dump with custom format
- Support for PostgreSQL 11 and 13+
- Parallel backup support
- Zabbix monitoring integration
- Automatic cleanup

**Platform:** Linux (Ubuntu, Debian, CentOS, RHEL) | PostgreSQL 11+

[📖 Documentation](https://github.com/agneralbuquerque/postgresql-backup-automation) | [⬇️ Download](https://github.com/agneralbuquerque/postgresql-backup-automation/releases)

---

### 🟣 Proxmox VE
**Repository:** [proxmox-backup-automation](https://github.com/agneralbuquerque/proxmox-backup-automation)

Automated backup solution for Proxmox Virtual Environment with Bash.

**Features:**
- VM and Container backups
- vzdump integration
- Automatic error cleanup
- Zabbix monitoring integration
- Storage management

**Platform:** Proxmox VE 6.x / 7.x / 8.x

[📖 Documentation](https://github.com/agneralbuquerque/proxmox-backup-automation) | [⬇️ Download](https://github.com/agneralbuquerque/proxmox-backup-automation/releases)

---

## 🚀 Quick Start

### 1. Choose Your Database System

Click on the repository link above for your specific database system.

### 2. Clone the Repository

```bash
# Example for MSSQL
git clone https://github.com/agneralbuquerque/mssql-backup-automation.git
cd mssql-backup-automation
```

### 3. Configure

Edit the configuration variables at the top of the script:

```powershell
# MSSQL Example
$ServerName = 'YOUR_SQL_SERVER'
$DatabaseNames = @("Database1", "Database2")
$BackupDirectory = "C:\Backups"
```

### 4. Test

```powershell
# Run manually first
.\backup_mssql.ps1
```

### 5. Schedule

```powershell
# Windows Task Scheduler (MSSQL)
# Or cron (Linux databases)
0 2 * * * /path/to/backup_mysql.sh
```

---

## 📊 Comparison Matrix

| Feature | MSSQL | MySQL | PostgreSQL | Proxmox |
|---------|-------|-------|------------|---------|
| **Platform** | Windows | Linux | Linux | Proxmox VE |
| **Language** | PowerShell | Bash | Bash | Bash |
| **Compression** | 7-Zip | gzip | gzip | vzdump |
| **Encryption** | ✅ | ✅ | ✅ | ✅ |
| **Integrity Check** | ✅ | ✅ | ✅ | ✅ |
| **Email Notifications** | ✅ | ✅ | ✅ | ✅ |
| **Zabbix Monitoring** | ✅ | ✅ | ✅ | ✅ |
| **Network Storage** | ✅ | ✅ | ✅ | ✅ |
| **Automatic Cleanup** | ✅ | ✅ | ✅ | ✅ |
| **Parallel Backup** | ❌ | ❌ | ✅ | ✅ |

---

## 🎓 Documentation

### General Guides
- [📖 Installation Guide](docs/INSTALLATION.md)
- [⚙️ Configuration Guide](docs/CONFIGURATION.md)
- [🔍 Troubleshooting](docs/TROUBLESHOOTING.md)
- [🔐 Security Best Practices](docs/SECURITY.md)
- [📈 Monitoring Setup](docs/MONITORING.md)

### Database-Specific
- [MSSQL Documentation](https://github.com/agneralbuquerque/mssql-backup-automation/blob/main/README.md)
- [MySQL Documentation](https://github.com/agneralbuquerque/mysql-backup-automation/blob/main/README.md)
- [PostgreSQL Documentation](https://github.com/agneralbuquerque/postgresql-backup-automation/blob/main/README.md)
- [Proxmox Documentation](https://github.com/agneralbuquerque/proxmox-backup-automation/blob/main/README.md)

---

## 🛡️ Security

All scripts follow security best practices:

- ✅ Credentials stored in variables (not hardcoded)
- ✅ Encrypted backups with strong passwords
- ✅ Secure file permissions
- ✅ Audit logging
- ✅ No sensitive data in logs

**Important:** Always review and test scripts in a non-production environment first.

[🔒 Security Policy](SECURITY.md) | [🐛 Report Vulnerability](https://github.com/agneralbuquerque/database-backup-suite/security/advisories/new)

---

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) first.

### How to Contribute

1. Fork the specific repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🌟 Support

If you find this project helpful, please consider:

- ⭐ Starring the repositories
- 🐛 Reporting bugs
- 💡 Suggesting new features
- 📖 Improving documentation
- 🤝 Contributing code

---

## 📞 Contact

**Agner Albuquerque**

- GitHub: [@agneralbuquerque](https://github.com/agneralbuquerque)
- Email: agner@pinguiminformatica.com.br

---

## 🏆 Acknowledgments

- Microsoft SQL Server Team
- MySQL/MariaDB Community
- PostgreSQL Global Development Group
- Proxmox VE Team
- Zabbix Community

---

## 📈 Project Stats

![GitHub stars](https://img.shields.io/github/stars/agneralbuquerque/database-backup-suite?style=social)
![GitHub forks](https://img.shields.io/github/forks/agneralbuquerque/database-backup-suite?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/agneralbuquerque/database-backup-suite?style=social)

---

<div align="center">

**Made with ❤️ by [Agner Albuquerque](https://github.com/agneralbuquerque)**

[⬆ Back to Top](#-database-backup-suite)

</div>
