This page describes how to install and deploy the DaVinci Project Server GUI.

Clone the Repository
git clone <your repo URL>

Start the Server
docker compose up -d
This launches:
- PostgreSQL 15
- The GUI application

Accessing the GUI
Open your browser and go to:
http://localhost:8090

Data Persistence
The PostgreSQL container uses a Docker volume to store data.
Stopping or restarting the container does not delete projects.

Updating the Application
- Pull the latest changes
- Rebuild the GUI container
- Restart the stack

Uninstalling
docker compose down
docker volume rm <volume name>
