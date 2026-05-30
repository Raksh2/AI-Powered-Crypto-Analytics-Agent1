# Project Structure

```
AI-Powered-Crypto-Analytics-Agent-main/
│
├── 📁 frontend/                      # React TypeScript Frontend
│   ├── 📁 public/
│   │   └── index.html               # HTML template
│   ├── 📁 src/
│   │   ├── 📁 components/           # Reusable UI components
│   │   │   ├── 📁 AI/              # AI chat components
│   │   │   │   ├── AIChatbot.tsx
│   │   │   │   ├── AIChatbot.css
│   │   │   │   ├── AIChatbotNew.tsx
│   │   │   │   ├── index.ts
│   │   │   │   └── test.ts
│   │   │   ├── 📁 Alerts/          # Price alert components
│   │   │   │   └── AlertsManager.tsx
│   │   │   ├── 📁 Auth/            # Authentication UI
│   │   │   │   ├── Login.tsx
│   │   │   │   ├── Register.tsx
│   │   │   │   ├── OTPInput.tsx
│   │   │   │   └── ProtectedRoute.tsx
│   │   │   ├── 📁 Charts/          # Chart visualization
│   │   │   │   └── ChartComponents.tsx
│   │   │   ├── 📁 Crypto/          # Cryptocurrency display
│   │   │   │   └── CryptoTable.tsx
│   │   │   ├── 📁 Layout/          # Layout & navigation
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Layout.tsx
│   │   │   │   └── Sidebar.tsx
│   │   │   ├── 📁 News/            # News & sentiment
│   │   │   │   ├── NewsAndSentiment.tsx
│   │   │   │   └── index.ts
│   │   │   ├── 📁 Trading/         # Trading signals
│   │   │   │   └── TradingSignals.tsx
│   │   │   ├── 📁 TradingView/     # Advanced charting
│   │   │   │   └── TradingViewWidget.tsx
│   │   │   ├── ErrorBoundary.tsx
│   │   │   └── RealTimeData.tsx
│   │   ├── 📁 pages/               # Application pages
│   │   │   ├── Dashboard.tsx
│   │   │   ├── LandingPage.tsx
│   │   │   ├── CryptoAnalysis.tsx
│   │   │   ├── Portfolio.tsx
│   │   │   ├── TradingSignalsPage.tsx
│   │   │   ├── AlertsPage.tsx
│   │   │   ├── NewsPage.tsx
│   │   │   ├── Analytics.tsx
│   │   │   ├── Profile.tsx
│   │   │   ├── Settings.tsx
│   │   │   ├── Auth.tsx
│   │   │   ├── Auth_new.tsx
│   │   │   └── AuthDebug.tsx
│   │   ├── 📁 services/            # API service layers
│   │   │   ├── cryptoAPI.ts
│   │   │   ├── enhancedCryptoAPI.ts
│   │   │   ├── simpleCryptoAPI.ts
│   │   │   ├── newsAPI.ts
│   │   │   └── simpleNewsAPI.ts
│   │   ├── 📁 contexts/
│   │   │   └── AuthContext.tsx
│   │   ├── 📁 store/               # State management
│   │   │   ├── authStore.ts
│   │   │   ├── authStore_new.ts
│   │   │   ├── marketStore.ts
│   │   │   ├── portfolioStore.ts
│   │   │   ├── alertsStore.ts
│   │   │   ├── newsStore.ts
│   │   │   └── tradingSignalsStore.ts
│   │   ├── 📁 config/
│   │   │   └── api.ts
│   │   ├── 📁 styles/
│   │   │   └── TradingView.css
│   │   ├── App.tsx
│   │   ├── App.simple.tsx
│   │   ├── index.tsx
│   │   ├── index.css
│   │   └── react-app-env.d.ts
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── .eslintrc.js
│
├── 📁 backend/                       # FastAPI Python Backend
│   ├── simple_backend.py            # Main API server ⚡
│   ├── auth_database.py             # User authentication
│   ├── database.py                  # Database operations
│   ├── models.py                    # Data models
│   ├── setup_database.py            # DB initialization
│   ├── technical_indicators.py      # TA calculations
│   ├── news_sentiment.py            # Sentiment analysis
│   ├── websocket_manager.py         # WebSocket handler
│   ├── requirements.txt             # Python dependencies
│   ├── .env.example                 # Environment template
│   ├── crypto_analytics.db          # SQLite database
│   ├── 📁 app/
│   │   ├── 📁 api/
│   │   │   └── 📁 api_v1/
│   │   │       ├── api.py
│   │   │       └── 📁 endpoints/
│   │   │           └── ai_chat.py
│   │   └── 📁 services/
│   │       ├── ai_chatbot.py
│   │       └── ml_predictor.py
│   └── 📁 __pycache__/
│
├── 📁 ai-models/                     # AI Model Implementations
│   ├── 📁 arima/
│   │   └── arima_predictor.py
│   └── 📁 lstm/
│       └── lstm_predictor.py
│
├── 📁 llm-model/                     # Machine Learning System 🤖
│   ├── train_lstm.py                # LSTM training
│   ├── ml_model.py                  # Random Forest model ⭐
│   ├── historical_generator.py      # Data generation
│   ├── data_preprocessor.py         # Feature engineering
│   ├── database_manager.py          # Training database
│   ├── config.py                    # ML configuration
│   ├── requirements.txt             # ML dependencies
│   ├── requirements_lstm.txt        # Full ML stack
│   ├── README.md                    # ML documentation
│   ├── RUN_LSTM_TRAINING.bat       # One-click training 🚀
│   ├── crypto_llm_training.db       # Training database
│   ├── 📁 models/                   # Trained ML models
│   │   ├── ml_model_random_forest_20251030_144436_history.json
│   │   ├── ml_model_random_forest_20251030_144452_history.json
│   │   ├── ml_model_random_forest_20251030_144616_history.json
│   │   ├── ml_model_random_forest_20251030_144655_history.json
│   │   ├── ml_model_random_forest_20251030_150308_history.json
│   │   └── ml_model_random_forest_20251101_100829.json
│   └── 📁 __pycache__/
│
├── 📁 .github/                       # GitHub Configuration
│   ├── copilot-instructions.md
│   └── SECURITY.md
│
├── 📁 .vscode/                       # VS Code settings
│   └── settings.json
│
├── 📄 README.md                      # This file
├── 📄 LICENSE                        # MIT License
├── 📄 GITHUB_PUSH_GUIDE.md          # GitHub deployment guide
├── 📄 QUICK_GIT_COMMANDS.md         # Git quick reference
├── 📄 start-frontend.bat            # Quick start frontend 🚀
├── 📄 start-backend.bat             # Quick start backend 🚀
├── 📄 .gitignore                     # Git ignore rules
├── 📄 .gitattributes                 # Git attributes
└── crypto_analytics.db              # Main application database
```
