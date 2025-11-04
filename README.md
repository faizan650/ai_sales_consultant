🤖 AI Sales Consultant

An intelligent, end-to-end AI Sales Forecasting and Advisory System that uses Prophet for time-series forecasting and GPT reasoning for business insights — all in a single Streamlit + FastAPI dashboard.

🧭 Overview

The AI Sales Consultant helps businesses:

📂 Upload Excel sales data

🔮 Generate 30-day forecasts with Prophet

📈 Visualize actual vs predicted sales

🎯 Measure forecast accuracy (MAE, MAPE, RMSE)

💼 Receive AI-generated business advice on marketing, pricing, inventory, and demand

💬 Chat naturally with a context-aware AI assistant

🧱 Folder Structure
ai_sales_consultant/
│
├── venv/                        ← Virtual environment
│
├── sales_forecast_app/
│   ├── main.py                  ← FastAPI backend
│   ├── core/                    ← Config, GPT client, chat memory
│   ├── forecasting/             ← Prophet forecasting logic
│   ├── rag/                     ← Data embeddings & retrieval
│   ├── advisor/                 ← AI business advice prompt builder
│   └── uploads/                 ← Uploaded Excel & forecast files
│
├── streamlit_app.py             ← Streamlit front-end dashboard
├── requirements.txt
└── .env

⚙️ Features

✅ Upload Excel file with date and sales columns
✅ Forecast 30 days of sales using Facebook Prophet
✅ Display Actual vs Predicted plots
✅ Show accuracy metrics (MAE, MAPE, RMSE)
✅ Get AI-generated business advice based on forecast trends
✅ Chat with your AI Sales Consultant — remembers conversation context

🧩 Tech Stack
Layer	Technology
Frontend	Streamlit
Backend	FastAPI
Forecasting	Prophet
Vector DB (RAG)	Chroma
LLM	GPT-4o-mini (via OpenAI API)
Data Processing	Pandas, NumPy
Visualization	Matplotlib

🔐 Environment Setup

Create a .env file inside your project root:

OPENAI_API_KEY=sk-your-api-key-here

⚙️ Installation & Run Instructions
1️⃣ Create Virtual Environment
cd ai_sales_consultant
python -m venv venv
venv\Scripts\activate     # Windows
# or source venv/bin/activate  (Mac/Linux)
pip install -r requirements.txt

2️⃣ Start Backend API
uvicorn sales_forecast_app.main:app --reload


📍 Access API Docs → http://127.0.0.1:8000/docs

3️⃣ Launch Streamlit Dashboard
streamlit run streamlit_app.py


📍 Open → http://localhost:8501

🧠 How It Works
⚡ 1. Data Upload

User uploads an Excel file (date, sales columns).
The backend stores it in /uploads and builds vector embeddings for contextual understanding.

🔮 2. Prophet Forecasting

Predicts sales for the next 30 days

Generates forecast file (_forecast.xlsx)

Computes accuracy metrics: MAE, MAPE, RMSE

💼 3. AI-Driven Advice

Generates a custom prompt using forecast stats

GPT analyzes trend (increasing/decreasing)

Returns actionable recommendations for:

📈 Marketing

💰 Pricing

📦 Inventory

🧮 Demand Planning

💬 4. Chat Memory

Users can chat with the AI assistant

Conversation history is remembered per session

Contextual follow-up questions yield more intelligent responses

📊 Example Workflow

1️⃣ Upload monthly_sales.xlsx
2️⃣ Click 📊 Generate Forecast
3️⃣ View:

Actual vs Predicted graph

Accuracy metrics

GPT-generated business advice
4️⃣ Ask your assistant:

What should I focus on to increase next month’s revenue?

The assistant uses your forecast context to respond intelligently.


📈 Example Output

Forecast Summary

Average predicted sales: 24,380.55  
Trend: increasing (+12.8%)  
Top predicted dates:
2025-12-01: 29,221.45  
2025-12-02: 28,910.30  
2025-12-03: 28,745.50


AI Business Advice

📈 Marketing: Increase campaigns around peak dates using social channels.
💰 Pricing: Gradually raise prices 3–5% during high-demand periods.
📦 Inventory: Maintain 15–20% buffer stock during the upward trend.
🧮 Demand Planning: Re-evaluate supplier lead times to meet upcoming demand.

🧰 Accuracy Metrics Explained
Metric	Formula	Interpretation
MAE	Mean Absolute Error	Average forecast deviation
MAPE	Mean Absolute Percentage Error	% deviation from actual values
RMSE	Root Mean Squared Error	Penalizes large errors more heavily

🪶 Future Enhancements

Multi-product or regional forecasting

SQL database support (PostgreSQL/MySQL)

CSV/PDF ingestion

Interactive Plotly visualization

Model comparison dashboard (Prophet vs ARIMA vs LSTM)


🧑‍💼 Author

Faizan Mohammed
Data Engineering & AI Solutions | Smart Forecasting Systems
📧 [farooquifaizan650@gmail.com.com]