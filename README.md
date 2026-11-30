# போளை (Polai) Game

A browser-based போளை (Polai) marble game built with HTML Canvas, JavaScript, Flask and Flask-SocketIO.

## Game modes

- **Computer:** play against the computer.
- **Local 2 Player:** two people play on the same device.
- **Online 2 Player:** create a room, share its six-character code, and let another player join.

## Run locally on Windows

1. Install Python 3.10 or newer.
2. Open this folder in VS Code and open **Terminal → New Terminal**.
3. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

4. Install packages:

   ```powershell
   pip install -r requirements.txt
   ```

5. Start the server:

   ```powershell
   python app.py
   ```

6. Open **http://127.0.0.1:5000** in Chrome.

Important: do not double-click `index.html` or open it as a `file://` URL. Flask must serve the page for the backend and online multiplayer connection to work.

## Deploy on Render

This repository contains `render.yaml`. In Render:

1. Choose **New + → Blueprint**.
2. Connect GitHub and select **hemanth067/kancha-game**.
3. Review and apply the blueprint.
4. Wait for the deploy to finish, then open the Render URL.

The start command uses one Gunicorn worker with threads. Keep one worker because online rooms are currently stored in server memory.

## Current limitations

- Online rooms and game sessions are stored in memory. They are cleared when the server restarts or sleeps.
- The free Render service may sleep when inactive.
- For persistent online rooms and reconnect support, a shared database and Socket.IO message queue would be a future upgrade.
