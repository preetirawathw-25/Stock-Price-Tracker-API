# Stock Price Tracker API

A Node.js Express server that fetches real-time and historical stock price data from Yahoo Finance and stores it in Google Sheets. Demonstrates full-stack development skills with external API integration, data processing, and cloud services.

---

## 🚀 Tech Stack

| Category | Technology |
|----------|------------|
| **Runtime** | Node.js |
| **Framework** | Express.js |
| **Stock Data API** | Yahoo Finance (yahoo-finance2) |
| **Cloud Storage** | Google Sheets API (googleapis) |
| **CORS** | cors middleware |

---

## 📋 Features

- **Real-time Stock Prices** — Fetches current market price for any Indian stock (NSE)
- **Historical Data** — Retrieves last 100 days of daily stock data
- **RSI Calculation** — Computes 14-day Average Gains/Losses for technical analysis
- **Google Sheets Integration** — Automatically creates sheets per stock and stores data
- **Daily Updates** — Endpoint to append today's stock data to existing sheets
- **RESTful API** — Clean endpoint design with proper error handling

---

## 📁 Project Structure

```
pricer/
├── proxy-server.js      # Main Express server with all endpoints
├── package.json         # Dependencies and scripts
├── file.json.example   # Template for Google API credentials (add your own file.json)
├── render.yaml         # Deployment configuration (Render)
├── render-build.sh     # Build script for deployment
└── README.md           # Project documentation
```

---

## 🛠️ What I Learned

Building this project taught me:

1. **External API Integration** — Working with third-party APIs (Yahoo Finance) and handling async/await patterns
2. **Google Cloud Services** — Setting up Google Sheets API with OAuth 2.0 and service accounts
3. **Data Processing** — Transforming raw financial data into structured formats with calculations
4. **Express.js Fundamentals** — Building REST endpoints, middleware (CORS), and error handling
5. **Deployment** — Deploying Node.js apps to cloud platforms (Render)
6. **Environment Configuration** — Managing API credentials and sensitive data

---

## ⚡ How to Run

### Prerequisites
- Node.js (v14+)
- Google Cloud service account with Sheets API enabled

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/pricer.git
cd pricer

# Install dependencies
npm install
```

### Setup Google Sheets

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project and enable the **Google Sheets API**
3. Create a **Service Account** and download the JSON key file
4. Rename the downloaded file to `file.json` and place it in the project root
5. Share your Google Sheet with the service account email (found in `file.json` as `client_email`)

Your `file.json` should look like this (all values come from the downloaded key file):

```json
{
  "type": "service_account",
  "project_id": "your-project-id",
  "private_key_id": "your-private-key-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "client_email": "your-service-account@your-project.iam.gserviceaccount.com",
  "client_id": "your-client-id",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "your-client-x509-cert-url",
  "universe_domain": "googleapis.com"
}
```

> **Note:** `file.json` is gitignored and not included in this repo. You must create it yourself from your own Google Cloud service account.

### Run the Server

```bash
npm start
```

Server runs at `http://localhost:3000`

---

## 📡 API Endpoints

### Get Stock Data
```
GET /:stockCode
```
Fetches current price and stores 100 days of historical data in Google Sheets.

**Example:**
```
GET /RELIANCE
```

**Response:**
```json
{
  "stockCode": "RELIANCE",
  "price": 2850.50
}
```

### Update Daily Data
```
GET /:stockCode/update
```
Appends today's stock data to the existing sheet.

**Example:**
```
GET /RELIANCE/update
```

---

## 📸 Demo

The API stores data in Google Sheets with the following columns:

| Date | Close Price | Change | Gain | Loss | Avg Gain (14d) | Avg Loss (14d) |
|------|-------------|--------|------|------|----------------|----------------|
| 29/04/2026 10:30:00 | 2850.50 | 15.20 | 15.20 | 0 | 12.45 | 8.20 |

---



## 📄 License

MIT License — feel free to use this for learning or as a portfolio project!

---

## 👤 Author

**Preeti** — Aspiring Full-Stack Developer

Built to demonstrate API integration and cloud skills.