git clone https://github.com/YOUR_USERNAME/MythBusterAI.git
cd MythBusterAI
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
pip install -r requirements.txt
export OPENAI_API_KEY="your_api_key"  # or set in .env
python app.py
