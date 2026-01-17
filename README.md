# Web Scraper Tool for Small Businesses

🔍 A professional web scraping application that extracts data from websites and downloads it as Excel files.

## 🌐 Live Deployments

### Frontend Website
**URL:** https://amalsp220.github.io/web-scraper-frontend/

A beautiful, user-friendly interface built with HTML, CSS, and JavaScript.

### Backend API (Hugging Face Space)
**URL:** https://huggingface.co/spaces/amalsp/web-scraper-app

Powered by FastAPI and hosted on Hugging Face Spaces.

## ✨ Features

- **Multiple Extraction Modes:**
  - 📊 **Tables** - Extract tabular data from web pages
  - 🔗 **Links** - Collect all links from a webpage
  - 📝 **Products/Content** - Extract all visible text content

- **Excel Export** - Automatically download scraped data as .xlsx files
- **Clean UI** - Modern, responsive design with gradient backgrounds
- **Free Hosting** - Uses GitHub Pages (frontend) and Hugging Face Spaces (backend)
- **CORS Enabled** - Allows cross-origin requests for seamless integration

## 🛠️ Technology Stack

### Frontend
- HTML5
- CSS3 (with modern gradients and animations)
- Vanilla JavaScript (Fetch API)
- GitHub Pages (hosting)

### Backend
- Python 3.10+
- FastAPI (web framework)
- BeautifulSoup4 (web scraping)
- Pandas (data processing)
- OpenPyXL (Excel generation)
- Hugging Face Spaces (hosting)

## 📦 Repository Structure

```
web-scraper-frontend/
├── index.html          # Main frontend application
└── README.md          # This file

web-scraper-app/       # Backend repository (Hugging Face)
├── main.py            # FastAPI application
├── requirements.txt   # Python dependencies
├── Dockerfile         # Container configuration
└── static/            # Static files
```

## 🚀 How to Use

1. Visit https://amalsp220.github.io/web-scraper-frontend/
2. Enter the URL of the website you want to scrape
3. Select what you want to extract (Tables, Links, or Products)
4. Click "Extract Data"
5. Your Excel file will download automatically!

## 💡 Use Cases

- **Market Research** - Extract competitor pricing tables
- **Lead Generation** - Collect contact links from directories
- **Content Analysis** - Gather product descriptions
- **Data Collection** - Extract structured data for analysis

## 🔐 Privacy & Security

- No data is stored on servers
- All scraping is done in real-time
- Files are generated on-demand
- No user tracking or analytics

## 🌟 API Endpoints

### POST /scrape

Extract data from a URL and return as Excel file.

**Request Body:**
```json
{
  "url": "https://example.com",
  "mode": "table"  // Options: "table", "links", "content"
}
```

**Response:**
Excel file download (application/vnd.openxmlformats-officedocument.spreadsheetml.sheet)

## 📝 License

This project is free to use for small businesses and personal projects.

## 👨‍💻 Developer

Created by [amalsp220](https://github.com/amalsp220)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## ⭐ Show Your Support

Give a ⭐️ if this project helped you!

---

**Note:** This tool is designed for ethical web scraping. Always respect website terms of service and robots.txt files.
