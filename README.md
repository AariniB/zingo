# 🌐 Proxy Website

A free, accessible proxy website built with Node.js and React. Browse, test, and submit free proxies with an easy-to-use interface.

## ✨ Features

- 📋 **Browse Proxies** - View all available free proxies with details (IP, port, protocol, country, speed, uptime)
- 🔍 **Filter Proxies** - Filter by protocol, country, and speed
- 🧪 **Test Proxies** - Test proxy connections to check if they're working
- ➕ **Add Proxies** - Submit new free proxies to the community
- 📊 **Statistics** - View overall proxy statistics and metrics
- 📋 **Copy Features** - Easily copy IP addresses and ports with one click

## 🛠️ Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **Axios** - HTTP client
- **CORS** - Cross-origin resource sharing
- **Body Parser** - Request body parsing

### Frontend
- **React 18** - UI library
- **Axios** - HTTP client
- **CSS3** - Styling with modern gradients and animations

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Step 1: Clone the Repository
```bash
git clone https://github.com/AariniB/zingo.git
cd zingo
```

### Step 2: Install Dependencies

Install backend dependencies:
```bash
npm install
```

Install frontend dependencies:
```bash
cd client
npm install
cd ..
```

Or install all at once:
```bash
npm run install-all
```

## 🚀 Running the Application

### Option 1: Run Backend and Frontend Separately

**Terminal 1 - Start the Backend:**
```bash
npm start
```
Backend will run on `http://localhost:5000`

**Terminal 2 - Start the Frontend:**
```bash
npm run client
```
Frontend will run on `http://localhost:3000`

### Option 2: Use the Dashboard
Once both are running, open your browser and navigate to:
```
http://localhost:3000
```

## 📚 API Endpoints

### Get All Proxies
```
GET /api/proxies
Query Parameters:
  - protocol: HTTP, HTTPS, SOCKS5
  - country: Country name
  - speed: Fast, Medium, Slow

Example: /api/proxies?protocol=HTTP&country=India
```

### Get Single Proxy
```
GET /api/proxies/:id
```

### Test Proxy Connection
```
POST /api/test-proxy
Body:
{
  "ip": "192.168.1.1",
  "port": 8080
}
```

### Add New Proxy
```
POST /api/proxies
Body:
{
  "ip": "192.168.1.1",
  "port": 8080,
  "protocol": "HTTP",
  "country": "India"
}
```

### Get Statistics
```
GET /api/stats
```

### Health Check
```
GET /health
```

## 🎨 Features Breakdown

### 📋 Proxy List
- View all available proxies in a grid layout
- Each proxy card shows: IP, port, country, protocol, speed, and uptime percentage
- Color-coded status indicators (green for good uptime, orange for fair, red for poor)
- Copy buttons for easy IP/port copying

### 🔍 Filter
- Filter proxies by:
  - **Protocol**: HTTP, HTTPS, SOCKS5
  - **Country**: Any country name
  - **Speed**: Fast, Medium, Slow
- Real-time filtering with reset option

### 🧪 Test Proxy
- Enter IP address and port
- Get instant feedback on proxy status
- Shows response time and working status
- Visual indicators for success/failure

### ➕ Add Proxy
- Submit new free proxies to the community
- Required fields: IP, Port, Protocol, Country
- Validation and confirmation messages
- Important notes about responsible usage

### 📊 Statistics
- Total number of proxies
- Average uptime across all proxies
- Number of countries covered
- List of supported protocols
- Information about the service

## 📋 Sample Proxy Data

The application comes with sample free proxies:
- 🇮🇳 India - 103.99.10.214:80
- 🇿🇦 South Africa - 154.72.82.246:8080
- 🇩🇪 Germany - 185.217.116.18:3128
- 🇧🇷 Brazil - 200.174.198.86:8008
- 🇪🇬 Egypt - 41.76.155.226:8080
- 🇰🇪 Kenya - 102.129.249.120:3128

## ⚙️ Configuration

Edit `.env` file to change:
```
PORT=5000
NODE_ENV=development
```

## 📂 Project Structure

```
zingo/
├── server.js                 # Backend server
├── package.json              # Backend dependencies
├── .env                       # Environment variables
├── .gitignore                # Git ignore rules
├── README.md                 # This file
└── client/
    ├── public/
    │   └── index.html        # HTML template
    ├── src/
    │   ├── App.js            # Main App component
    │   ├── App.css           # App styles
    │   ├── index.js          # React entry point
    │   ├── index.css         # Global styles
    │   └── components/
    │       ├── ProxyList.js
    │       ├── ProxyList.css
    │       ├── ProxyFilter.js
    │       ├── ProxyFilter.css
    │       ├── TestProxy.js
    │       ├── TestProxy.css
    │       ├── AddProxy.js
    │       ├── AddProxy.css
    │       ├── ProxyStats.js
    │       └── ProxyStats.css
    └── package.json          # Frontend dependencies
```

## 🚨 Disclaimer

⚠️ **Important:** This application is for educational and testing purposes only. Please note:

- Always use proxies responsibly and legally
- Respect the proxy provider's terms of service
- Respect the websites' terms of service when accessing through proxies
- Do not use proxies for illegal activities
- Test before using proxies in production
- Some proxies may be slow or unreliable

## 📝 Usage Tips

1. **Testing Proxies**: Use the "Test Proxy" tab to verify proxies before use
2. **Adding Proxies**: Only add working, free, and publicly accessible proxies
3. **Filtering**: Use filters to find proxies specific to your needs
4. **Performance**: Sort by speed and uptime for better performance
5. **Documentation**: Check the API documentation for integration

## 🤝 Contributing

To contribute:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Troubleshooting

### Port Already in Use
If port 5000 or 3000 is already in use:
```bash
# For Linux/Mac
lsof -i :5000
kill -9 <PID>

# For Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### CORS Issues
Make sure the frontend is pointing to the correct backend URL. Check the `API_URL` in `client/src/App.js`

### Dependencies Not Installing
Try clearing npm cache:
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Made with ❤️ by AariniB**

Happy proxy browsing! 🚀
