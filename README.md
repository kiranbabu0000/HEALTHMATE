🗂 Project Structure
healthmate/
├── app.py               # Flask backend — routes & Gemini API integration
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variable template
├── README.md
├── templates/
│   └── index.html       # Main SPA template (served by Flask)
└── static/
    ├── css/
    │   └── styles.css   # Responsive stylesheet (mobile + tablet + desktop)
    ├── js/
    │   └── script.js    # All frontend logic
    └── images/          # Static assets folder
🚀 Getting Started
1. Clone / download the project
cd healthmate
2. Install Python dependencies
pip install -r requirements.txt
3. Configure your Gemini API key
cp .env.example .env
Open .env and add your key:

GEMINI_API_KEY=your_actual_key_here
Get a free API key at https://aistudio.google.com/app/apikey

4. Run the app
python app.py
Open your browser at http://localhost:5000
