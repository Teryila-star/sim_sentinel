SIM Sentinel – Quick Start
Monitor SIM card changes on Android, send alerts via email/SMS, and log events with a simple web UI.

✅ Requirements
Python 3.10+

Termux (with termux-api)

cloudflared or ngrok

Gmail App Password

FastAPI + Uvicorn

🛠️ Setup
bash
Copy code
pkg install python git termux-api -y
pip install fastapi uvicorn requests python-dotenv
git clone https://github.com/your-username/sim_sentinel.git
cd sim_sentinel
Create .env:

env
Copy code
EMAIL_SENDER=your@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_RECEIVER=your@gmail.com
SERVER_URL=http://127.0.0.1:8003/api/log
▶️ Run
bash
Copy code
python sim_sentinel.py         # Start monitoring
uvicorn sim_sentinel_server:app --port 8003  # Start server
./cloudflared tunnel --url http://127.0.0.1:8003
🌐 Access
Go to:
http://localhost:8003/update-numbers to update SIM 1 & SIM 2.

# sim_sentinel
