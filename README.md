# Oral Cancer Detection System

A Flask-based web application for detecting oral cancer using machine learning. The system provides image upload functionality, user authentication, and a comprehensive dashboard for tracking analysis history.

## Features

- **ML-Powered Detection**: Uses deep learning model to analyze oral images
- **User Authentication**: Secure signup/login system with JWT tokens
- **Interactive Dashboard**: Track analysis history and statistics
- **Mock Testing**: Development endpoint for testing without ML model
- **Responsive Frontend**: Modern UI with multiple pages

## Project Structure

```
oral_cancer_detection/
├── backend/
│   ├── app.py              # Main Flask application
│   ├── auth.py             # Authentication system
│   ├── predict.py          # ML prediction logic
│   ├── model.py            # Model architecture
│   ├── train.py            # Training script
│   └── model.pth           # Trained model weights
├── frontend/
│   ├── index.html          # Main page
│   ├── detection.html     # Detection interface
│   ├── about.html          # About page
│   ├── contact.html        # Contact page
│   ├── style.css           # Styles
│   └── script.js           # Frontend logic
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd oral_cancer_detection
```

2. Create and activate virtual environment:
```bash
python -m venv myvenv
myvenv\Scripts\activate  # Windows
source myvenv/bin/activate  # Linux/Mac
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Start the Flask application:
```bash
cd backend
python app.py
```

2. Open your browser and navigate to:
```
http://localhost:5000
```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user info

### Prediction
- `POST /predict` - Real ML prediction
- `POST /predict_mock` - Mock prediction for testing

### User Data
- `GET /api/user/analyses` - Get analysis history
- `POST /api/user/analysis` - Save analysis
- `GET /api/user/stats` - Get user statistics
- `GET /api/user/notifications` - Get notifications

## Technology Stack

- **Backend**: Flask, Python
- **Frontend**: HTML, CSS, JavaScript
- **ML Framework**: PyTorch
- **Database**: MongoDB
- **Authentication**: JWT, bcrypt
- **Image Processing**: Pillow

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Commit and push
5. Create a Pull Request

## License

This project is for educational and research purposes. Please ensure you have proper permissions for any medical data used.

## Contact

For questions or support, please create an issue in the repository.
