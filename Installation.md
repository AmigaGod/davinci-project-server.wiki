This page describes how to install, update, and remove the DaVinci Project Server GUI.
The project includes helper scripts to simplify deployment and maintenance.

1. Clone the Repository
git clone <your repository URL>
cd <your repository folder>



2. Installation Using install.sh (Recommended)
The project includes an install.sh script that automatically sets up and starts the entire stack.
Run:
./install.sh


The script performs the following actions:
- Builds or pulls the required Docker images
- Creates necessary Docker volumes
- Starts the PostgreSQL and GUI containers
- Ensures correct port mappings
- Verifies that the stack is running
After installation, the GUI will be available in your browser.

3. Manual Installation (Alternative)
If you prefer not to use install.sh, you can start the stack manually:
docker compose up -d


This launches:
- PostgreSQL 15
- The GUI application

4. Updating the Application Using update.sh
To update the application to the latest version, use:
./update.sh


This script performs:
- Pulling the latest changes from the repository
- Rebuilding the GUI container
- Restarting the Docker stack
- Applying any required migrations or cleanup steps
This is the recommended way to keep your installation up to date.

5. Uninstalling Using uninstall.sh
To completely remove the application, run:
./uninstall.sh


This script:
- Stops all running containers
- Removes the containers
- Removes associated Docker volumes
- Cleans up leftover files or temporary data
Important: Running uninstall.sh will delete all stored projects unless you have backups.

6. Accessing the GUI
After installation, open your browser and go to:
http://localhost:8090


If running on a server, replace localhost with the server’s IP address.

7. Data Persistence
Project data is stored inside a Docker volume.
This ensures that:
- Restarting containers does not delete data
- Updates do not overwrite existing projects
Only uninstall.sh removes the data volume.

8. Troubleshooting
If the GUI does not start:
- Ensure Docker is running
- Run docker compose logs
- Verify that port 8090 is not in use
- Re-run install.sh


