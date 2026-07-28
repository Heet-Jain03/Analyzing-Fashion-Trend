# Fashion Trend Analyzer ✨

A modern, AI-powered web application that analyzes fashion trends from outfit photos using machine learning.

## 🎨 Modern Frontend Features

### Visual Enhancements
- **Animated Gradient Background** - Dynamic color-shifting gradients that create a stunning visual experience
- **Glass Morphism UI** - Frosted glass effect cards with backdrop blur for a modern aesthetic
- **Floating Particles** - Canvas-based particle animation in the background
- **Smooth Animations** - CSS3 animations and transitions throughout the interface
- **Responsive Design** - Mobile-first approach with adaptive layouts

### Interactive Elements
- **Loading Overlay** - Animated spinner during image analysis
- **Progress Bar Animations** - Smoothly animated confidence meters
- **Ripple Effects** - Click animations on buttons
- **Card Hover Effects** - Lift and shadow effects on interaction
- **Parallax Scrolling** - Dynamic background position on scroll

### Design Highlights
- **Modern Typography** - Inter font family for clean, professional look
- **Custom Scrollbar** - Gradient-styled scrollbar matching the theme
- **Gradient Buttons** - Multi-color animated gradient buttons
- **Color-Coded Predictions** - Visual distinction between trending and outdated styles
- **Confidence Indicators** - Visual progress bars with shimmer effects

## 🚀 Quickstart

1. Create and activate a virtual environment.

```bash
python -m venv .venv
. .venv/Scripts/activate  # Windows PowerShell
pip install -r requirements.txt
```

2. Place your `kaggle.json` file in `datasets/kaggle.json`. The app will copy it to `~/.kaggle/` on first run.

3. Run the app:

```bash
python app.py
```

On first run the app will:
- Download the Kaggle dataset `fawadhossaini1415/amazon-fashion-800k-user-reviews-dataset`
- Preprocess reviews into a compact CSV and extract top item/color trends
- Train Logistic Regression and Random Forest on TF-IDF features
- Save artifacts to `artifacts/`

Then open `http://localhost:5000`, upload an outfit photo and click Analyze.

## 🎯 Features

### Core Features
- **AI-Powered Analysis** - Machine learning models analyze fashion trends
- **Instant Results** - Real-time trend detection
- **Smart Suggestions** - Personalized style recommendations
- **Visual Feedback** - Color-coded predictions with confidence scores
- **Responsive Design** - Works seamlessly on all devices

### 🆕 New AI Features
- **💬 AI Fashion Chatbot** - Ask about colors, accessories, trends, and outfit tips
- **📜 Analysis History** - Track all your previous outfit analyses
- **🎯 Smart Recommendations** - ML-based outfit improvement suggestions
- **🤖 OpenAI Integration** - Optional GPT-3.5 for advanced AI responses
- **📊 Trend Tracking** - See your fashion evolution over time

## 📝 Notes

- This is a lightweight demo using review text as a proxy for trending vs outdated items.
- The image analyzer extracts dominant colors and synthesizes a short textual description to feed the text models, producing a simple trendiness score and suggestions.
- Frontend uses modern CSS3 features, JavaScript animations, and Bootstrap 5 for a premium user experience.
- **AI Chatbot**: Works without OpenAI API key using local intelligent responses, or use OpenAI for advanced AI features.
- **History**: Automatically saves all analyses to `artifacts/history.json` (easily upgradeable to database).

## 🔥 New Features Documentation

See [BACKEND_ENHANCEMENTS.md](BACKEND_ENHANCEMENTS.md) for detailed documentation on:
- AI Chatbot usage and capabilities
- History tracking system
- Recommendation engine
- API endpoints
- Future enhancements



