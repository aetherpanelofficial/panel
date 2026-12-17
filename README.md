# 🟠 AetherPanel

### Minecraft Server Management Panel

**A modern, self-hosted platform for managing Minecraft servers, nodes, users, and infrastructure from one centralized dashboard.**

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.1-orange?style=for-the-badge)
![License](https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge)
![Runtime](https://img.shields.io/badge/Node.js-Required-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/status-Active-success?style=for-the-badge)

</div>

---

## 📖 About AetherPanel

**AetherPanel** is a modern Minecraft server management platform developed by **AetherPanel Labs**.

Designed around a centralized panel and remote-node architecture, AetherPanel provides a unified environment for managing Minecraft server instances, monitoring resources, handling server files, viewing live console output, and managing user access.

Built using Node.js, Express, EJS, SQLite, and Socket.IO, the platform combines server administration and infrastructure management into a single web-based interface.

**Project Information**

| Property | Details |
|---|---|
| Project | AetherPanel |
| Developer | AetherPanel Labs |
| Current Version | `v1.0.1` |
| Category | Minecraft Server Management |
| Backend | Node.js |
| Database | SQLite |
| Architecture | Panel + Remote Node |
| License | Proprietary |

## ✨ Features

### 🖥️ Server Management
- Centralized Minecraft server management.
- Server configuration and resource allocation.
- Server status and operational controls.
- Support definitions for multiple Minecraft server software distributions.

### 🌐 Remote Node Infrastructure
- Remote node agent architecture.
- Panel-to-node communication.
- Remote server operation handling.
- Node connectivity and management components.

### 🎮 Minecraft Software Support

The application includes support definitions for:

- Vanilla
- Paper
- Purpur
- Spigot
- CraftBukkit
- Fabric
- Forge
- Quilt
- Velocity
- BungeeCord
- Waterfall

### 📟 Console & Monitoring
- Real-time console communication using Socket.IO.
- Server log handling.
- Resource statistics.
- Live-stat update components.
- Application-level logging.

### 📁 File & Backup Management
- Server file management components.
- Backup data structures.
- File activity tracking.
- Archive handling utilities.

### 👥 User Management
- User accounts and profiles.
- Role-based access structures.
- Sub-user permissions.
- Account status management.
- User notifications and preferences.

### 🔐 Security & Authentication
- Session-based authentication.
- Password hashing.
- Authenticated Socket.IO connections.
- Protected application routes.
- Configurable session secrets.

### ⚙️ Application Configuration
- Persistent SQLite settings.
- Configurable server directories.
- Logging and error tracking.
- External Minecraft software/version API integrations.

*Feature availability depends on the relevant implementation, configuration, and remote node agent.*

## 🧰 Technology Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Backend Framework | Express.js |
| Template Engine | EJS |
| Database | SQLite |
| Real-time Communication | Socket.IO |
| Authentication | Express Session, bcryptjs |
| File Uploads | Multer |
| Archive Management | Archiver, Unzipper |
| HTTP Client | Axios |
| Minecraft Data | prismarine-nbt |

## 📋 System Requirements

Before installing AetherPanel, ensure your environment includes:

- A supported Node.js LTS release.
- npm package manager.
- Linux server environment recommended.
- Complete AetherPanel application files.
- Required npm dependencies.
- Configured remote node agent.
- Network connectivity for supported external APIs.

For production deployments, use a properly configured Linux server with sufficient CPU, RAM, and storage for your expected workload.

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY
```

Replace the example values with your actual repository URL and project directory.

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Configure the environment variables supported by your installation.

| Variable | Description | Default |
|---|---|---|
| `PORT` | Web application port | `3000` |
| `SESSION_SECRET` | Session signing secret | Locally generated if unset |
| `SERVERS_DIR` | Server storage directory | `daemon/servers` |

**Production recommendation:** Always configure a strong, private `SESSION_SECRET`. Never publish credentials, environment files, or private configuration.

### 4. Start AetherPanel

If the project defines a start script:

```bash
npm start
```

Otherwise, use the entry point and startup instructions defined by the project.

### 5. Access the Dashboard

Open the following address in your browser:

```text
http://YOUR_SERVER_IP:3000
```

If you configured a different port, replace `3000` accordingly.

For public deployments, configure HTTPS through a secure reverse proxy.

## 🔗 Remote Node Architecture

AetherPanel uses a panel-and-node-oriented architecture.

The central application handles the management interface and application data, while remote node components are responsible for supported server operations.

**Basic architecture:**

```text
             AETHERPANEL
          Central Web Panel
                  |
                  |
           Panel Backend
                  |
          Node Communication
                  |
          +-------+-------+
          |               |
       Node 01          Node 02
          |               |
      Minecraft        Minecraft
       Servers          Servers
```

Before deploying production servers:

1. Install the matching remote node agent.
2. Configure node credentials and connectivity.
3. Verify panel-to-node communication.
4. Test server creation and operational controls.
5. Verify console, file, and statistics communication.
6. Configure firewall restrictions and secure management endpoints.

The panel may require a separately configured node agent to perform actual server operations.

## 🔒 Security Recommendations

Before exposing AetherPanel to the internet:

- [ ] Change or remove any default administrator credentials.
- [ ] Use strong and unique account passwords.
- [ ] Configure a secure `SESSION_SECRET`.
- [ ] Enable HTTPS.
- [ ] Keep Node.js and dependencies updated.
- [ ] Restrict node-management ports using firewall rules.
- [ ] Protect database files and backups.
- [ ] Keep environment variables and credentials private.
- [ ] Regularly back up server data.
- [ ] Review user permissions and administrative access.
- [ ] Test deployment security before inviting users.

**Important:** Never deploy a publicly accessible installation with default administrator credentials.

## 🗂️ Data & Storage

AetherPanel uses SQLite for application data storage.

| Resource | Location |
|---|---|
| Database | `database.db` |
| Application Logs | `logs/latest.log` |
| Default Server Directory | `daemon/servers` |
| Custom Server Directory | `SERVERS_DIR` |

Actual paths may differ depending on your deployment configuration.

Runtime databases, logs, uploaded files, credentials, and private server data should not be committed to a public repository.

## 🛠️ Troubleshooting

**Panel fails to start**

- Verify Node.js and npm installation.
- Run `npm install`.
- Check whether the configured port is available.
- Review terminal output and application logs.

**Node connection issues**

- Verify that the remote node agent is running.
- Check node credentials and configuration.
- Review firewall rules and network connectivity.

**Live console not working**

- Verify Socket.IO connectivity.
- Check reverse-proxy WebSocket configuration.
- Review node communication and application logs.

**Minecraft software versions unavailable**

- Verify outbound network access.
- Check the availability of upstream APIs.
- Review application request errors.

## 🗺️ Roadmap

Potential improvements for future releases:

- Enhanced node health monitoring.
- Improved installation automation.
- Expanded server monitoring.
- Additional infrastructure integrations.
- Advanced backup management.
- Improved deployment diagnostics.
- Expanded administrative capabilities.

*Roadmap items are not guaranteed release commitments.*

## 🤝 Contributions

AetherPanel is maintained by AetherPanel Labs.

External contributions, suggestions, and bug reports must comply with the project's proprietary licensing terms.

Submitting a contribution does not automatically grant permission to redistribute the Software or create unauthorized derivative distributions.

## 📜 License & Copyright

**AetherPanel is proprietary software owned by AetherPanel Labs and/or its respective copyright holders.**

Copyright © 2026 AetherPanel Labs. All Rights Reserved.

This repository is governed by the **AetherPanel Proprietary Software License** provided in the `LICENSE` file.

Unless expressly authorized in writing or otherwise permitted by applicable law, the following activities are prohibited:

- Unauthorized source code modification.
- Redistribution or republishing.
- Rebranding or misrepresentation.
- Unauthorized commercial exploitation.
- Unauthorized derivative works.
- False ownership or authorship claims.

Public repository availability does not constitute permission to use, modify, or redistribute the Software.

See the [`LICENSE`](LICENSE) file for the complete licensing terms.

---

## 👨‍💻 Developer

**AetherPanel Labs**

Creator & Maintainer of AetherPanel.

**Project:** AetherPanel  
**Release:** `v1.0.1`  
**Copyright:** © 2026 AetherPanel Labs

---

<div align="center">

### AETHERPANEL

**Powering Minecraft Infrastructure.**

*Built for server management. Designed for control.*

**© 2026 AetherPanel Labs. All Rights Reserved.**

</div>
