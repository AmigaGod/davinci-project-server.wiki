This page explains how to run the DaVinci Project Server GUI for the first time.

Requirements
- Docker
- Docker Compose
- A PostgreSQL database compatible with DaVinci Resolve
- A web browser

Quick Start
- Clone the repository
- Run docker compose up
- Open the GUI in your browser
- Connect DaVinci Resolve to the PostgreSQL server

Connecting Resolve to the Server
In DaVinci Resolve:
- Open Project Manager
- Select Project Server
- Add Project Library
- Choose Connect
- Enter the server IP and credentials

Default Ports
- GUI: 8090
- PostgreSQL: 5432

Stopping the Server
Use:
docker compose down
