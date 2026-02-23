# Agricultural Crop Production & Disease Prediction System

A comprehensive web application for farmers to predict crops, manage production, identify diseases, and market their produce.

## Features

### 1. User Authentication System
- **Login/Signup**: Secure user registration and login system
- **Credential Storage**: User credentials are stored in:
  - Browser localStorage (for immediate use)
  - JSON file structure (`users_credentials.json`) for backend integration
- **User Types**: Supports both Farmers and Buyers

### 2. Best Crop Prediction Based on Soil Nutrients
- Input soil test results (SHC - Soil Health Card):
  - Nitrogen (N) levels
  - Phosphorus (P) levels
  - Potassium (K) levels
  - pH Level
  - Organic Carbon percentage
- AI-powered crop recommendation based on nutrient analysis
- Visual crop suggestions with images

### 3. Step-by-Step Crop Production Guide
- Search for any crop to get detailed procedures
- Day-by-day cultivation guide
- **Notification System**: 
  - Enable notifications for selected crop
  - Receive reminders for each step of crop production
  - Real-time notifications panel

### 4. Disease Prediction & Pesticide Recommendation
- Upload images of diseased plants
- AI-powered disease identification
- Automatic pesticide recommendations based on disease type
- Lists best-suited pesticides available in the market

### 5. Direct Marketing Platform
- **Sell Crops**: List your crops for sale with quantity and price
- **Buy Crops**: Post your crop requirements
- Direct connection between farmers and buyers
- No middlemen - direct contact information
- Real-time listing updates

## How to Use

### Initial Setup
1. Open `agri.html` in a web browser
2. The login page will appear first

### Registration
1. Click "Create an account"
2. Fill in:
   - Full Name
   - Email
   - Password
   - User Type (Farmer/Buyer)
3. Click "Register"
4. You'll be automatically logged in

### Login
1. Enter your registered email and password
2. Click "Login"
3. Access all features

### Using Features

#### Crop Prediction
1. Navigate to "Crop Prediction" section
2. Enter your soil test results
3. Click "Predict Best Crop"
4. View recommended crop with detailed analysis

#### Step-by-Step Guide
1. Go to "Step-by-Step Guide" section
2. Search for your crop (e.g., "paddy", "wheat", "rajma")
3. View detailed day-by-day procedures
4. Enable notifications to get reminders

#### Disease Prediction
1. Go to "Disease Prediction" section
2. Click to upload an image of diseased plant
3. Click "Predict Disease"
4. View disease identification and pesticide recommendations

#### Marketing Platform
1. Go to "Marketing" section
2. **To Sell**: Fill crop details and click "List Crop for Sale"
3. **To Buy**: Fill requirement details and click "Post Requirement"
4. Browse available listings
5. Contact sellers/buyers directly

## File Structure

```
Agricultural/
├── agri.html                 # Main application file
├── users_credentials.json    # User credentials storage (JSON format)
├── sync_credentials.js      # Helper script for backend integration
└── README.md                # This file
```

## Credential Storage

### Current Implementation
- Credentials are stored in browser **localStorage**
- On registration, credentials are also downloaded as `users_credentials.json`
- This allows for both client-side storage and file-based backup

### Backend Integration
For production use with a backend server:
1. Use the `sync_credentials.js` helper script
2. Implement API endpoints to read/write `users_credentials.json`
3. Modify the JavaScript functions to call your backend API instead of localStorage

## Supported Crops

The application includes detailed guides for:
- Paddy (Rice)
- Wheat
- Rajma (Kidney Beans)
- Groundnut
- Redgram (Pigeon Pea)
- Maize
- Soybean
- Sugarcane
- Cotton
- Banana
- Tomato
- Brinjal
- Chilli
- Onion
- Mustard
- Barley
- Peanut
- Millet
- Sunflower
- Turmeric

## Technical Details

### Technologies Used
- HTML5
- CSS3
- JavaScript (Vanilla)
- LocalStorage API
- File API (for image uploads)

### Browser Compatibility
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

### Security Notes
- Passwords are stored in plain text in localStorage (for demo purposes)
- **For production**: Implement password hashing (bcrypt, etc.)
- Use HTTPS for secure connections
- Implement proper backend authentication

## Future Enhancements
- Backend API integration
- Real AI/ML models for disease prediction
- Weather integration
- SMS/Email notifications
- Payment gateway integration
- Advanced analytics dashboard

## Support
For issues or questions, use the "Contact" section in the application.

