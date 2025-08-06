# CryptoStats - Cryptocurrency Statistics API

A microservices-based cryptocurrency statistics tracking system built with Node.js, TypeScript, MongoDB, and NATS messaging.

## 🚀 Project Overview

CryptoStats consists of two microservices that work together to collect, store, and expose cryptocurrency data:

- **API Server** - REST API for retrieving cryptocurrency statistics and calculations
- **Worker Server** - Background service that triggers data collection every 15 minutes

## 🏗️ Architecture

```
┌─────────────────┐    NATS Events    ┌─────────────────┐
│   Worker Server │ ────────────────► │   API Server    │
│                 │                   │                 │
│ • Runs every    │                   │ • REST API      │
│   15 minutes    │                   │ • MongoDB       │
│ • Publishes     │                   │ • CoinGecko API │
│   events        │                   │ • Statistics    │
└─────────────────┘                   └─────────────────┘
```

## 📋 Features

- **Real-time Data Collection**: Fetches cryptocurrency data from CoinGecko API
- **Statistical Analysis**: Calculates standard deviation of prices
- **Event-Driven Architecture**: Uses NATS for inter-service communication
- **RESTful API**: Clean endpoints for data retrieval
- **MongoDB Storage**: Persistent data storage with timestamps
- **TypeScript**: Type-safe development

## 🛠️ Tech Stack

- **Backend**: Node.js, TypeScript, Express.js
- **Database**: MongoDB with Mongoose ODM
- **Message Queue**: NATS
- **External API**: CoinGecko API
- **Development**: Nodemon, ts-node

## 📁 Project Structure

```
cryptostats/
├── api-server/                 # Main API server
│   ├── src/
│   │   ├── app.ts             # Express app setup
│   │   ├── config/
│   │   │   └── env.ts         # Environment configuration
│   │   ├── controller/
│   │   │   └── cryptoController.ts  # API route handlers
│   │   ├── helper/
│   │   │   ├── db.ts          # MongoDB connection
│   │   │   ├── nats.ts        # NATS connection
│   │   │   └── utils.ts       # Utility functions
│   │   ├── models/
│   │   │   └── CryptoStats.ts # MongoDB schema
│   │   ├── routes/
│   │   │   └── cryptoRoutes.ts # API routes
│   │   └── services/
│   │       └── cryptoService.ts # Business logic
│   ├── package.json
│   └── tsconfig.json
└── worker-server/              # Background worker
    ├── src/
    │   ├── worker.js          # Main worker logic
    │   └── utils/
    │       └── nats.js        # NATS utilities
    └── package.json
```

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- MongoDB instance
- NATS server
- CoinGecko API key

### 1. Clone the Repository

```bash
git clone <repository-url>
cd cryptostats
```

### 2. Setup API Server

```bash
cd api-server
npm install
```

Create a `.env` file based on `env.example`:

```env
PORT=3000
MONGO_DB_URI=mongodb://localhost:27017/cryptostats
NATS_URL=nats://localhost:4222
COINGECKO_API_KEY=your_coingecko_api_key_here
```

### 3. Setup Worker Server

```bash
cd ../worker-server
npm install
```

Create a `.env` file based on `env.example`:

```env
NATS_URL=nats://localhost:4222
```

### 4. Start the Services

**Terminal 1 - Start API Server:**

```bash
cd api-server
npm run dev
```

**Terminal 2 - Start Worker Server:**

```bash
cd worker-server
npm start
```

## 📚 API Documentation

### Base URL

```
http://localhost:3000/api
```

### Endpoints

#### 1. Get Cryptocurrency Statistics

```http
GET /stats?coin={coin_name}
```

**Query Parameters:**

- `coin` (required): One of `bitcoin`, `ethereum`, or `matic-network`

**Response:**

```json
{
  "price": 40000,
  "marketCap": 800000000,
  "24hChange": 3.4
}
```

**Example:**

```bash
curl "http://localhost:3000/api/stats?coin=bitcoin"
```

#### 2. Get Price Standard Deviation

```http
GET /deviation?coin={coin_name}
```

**Query Parameters:**

- `coin` (required): One of `bitcoin`, `ethereum`, or `matic-network`

**Response:**

```json
{
  "deviation": 4082.48
}
```

**Example:**

```bash
curl "http://localhost:3000/api/deviation?coin=ethereum"
```

## 🔧 Configuration

### Environment Variables

#### API Server

- `PORT`: Server port (default: 3000)
- `MONGO_DB_URI`: MongoDB connection string
- `NATS_URL`: NATS server URL
- `COINGECKO_API_KEY`: CoinGecko API key

#### Worker Server

- `NATS_URL`: NATS server URL

### Supported Cryptocurrencies

The system currently tracks:

- **bitcoin** (BTC)
- **ethereum** (ETH)
- **matic-network** (MATIC)

## 🔄 Data Flow

1. **Worker Server** publishes a `crypto.update` event every 15 minutes
2. **API Server** receives the event and triggers `storeCryptoStats()`
3. **CoinGecko API** is called to fetch current cryptocurrency data
4. **MongoDB** stores the fetched data with timestamps
5. **API Endpoints** serve the stored data and calculations

## 📊 Data Model

### CryptoStats Schema

```typescript
{
  coinId: string,           // Cryptocurrency ID (e.g., "bitcoin")
  name: string,            // Display name (e.g., "Bitcoin")
  currentPrice: number,    // Current price in USD
  marketCap: number,       // Market capitalization in USD
  priceChange24h: number,  // 24-hour price change percentage
  timestamp: Date          // Data collection timestamp
}
```

## 🧪 Development

### Available Scripts

**API Server:**

```bash
npm run dev      # Start development server with hot reload
npm run build    # Build TypeScript to JavaScript
npm start        # Start production server
```

**Worker Server:**

```bash
npm start        # Start the worker
```

### Testing the System

1. Start both servers
2. Wait for the first data collection (or trigger manually)
3. Test the API endpoints:

   ```bash
   # Get Bitcoin stats
   curl "http://localhost:3000/api/stats?coin=bitcoin"

   # Get Ethereum deviation
   curl "http://localhost:3000/api/deviation?coin=ethereum"
   ```

## 🔍 Monitoring

- Check console logs for data collection events
- Monitor MongoDB for stored data
- Verify NATS connection status in both services

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues and questions, please open an issue in the repository or contact the development team.
