# Go WebSocket Stream Engine

A high-performance, multi-exchange cryptocurrency WebSocket streaming engine built in Go. This engine provides real-time market data aggregation, order book analysis, and trade flow monitoring across multiple cryptocurrency exchanges.

## 🚀 Features

- **Multi-Exchange Support**: Binance, OKX, and extensible architecture for additional exchanges
- **Real-Time Data Streaming**: WebSocket connections with automatic reconnection and error handling
- **Order Book Analysis**: Deep order book processing with liquidity analysis
- **Trade Flow Monitoring**: Real-time trade data with volume and price impact analysis
- **OHLCV Candle Generation**: Multi-timeframe candle generation from tick data
- **Concurrent Processing**: High-performance concurrent data processing
- **Message Broadcasting**: Redis-based message broadcasting system
- **Historical Data Integration**: Seamless fusion of historical and real-time data

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Exchange APIs │────│  WebSocket       │────│   Data          │
│   (Binance/OKX) │    │  Connectors      │    │   Processors    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Redis         │────│  Message         │────│   Analytics     │
│   Broadcasting  │    │  Batcher         │    │   Engine        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 📁 Project Structure

```
├── cmd/
│   └── main.go                 # Application entry point
├── internal/
│   ├── exchanges/              # Exchange-specific connectors
│   │   ├── binance.go         # Binance WebSocket connector
│   │   └── okx.go             # OKX WebSocket connector
│   ├── analytics/              # Data analysis modules
│   │   ├── orderbook_analyzer.go
│   │   ├── order_flow_analyzer.go
│   │   ├── ohlcv_candle_generator.go
│   │   └── multi_timeframe_coordinator.go
│   └── detectors/              # Pattern detection
│       ├── momentum.go
│       └── mean_reversion.go
├── pkg/
│   ├── broadcaster/            # Message broadcasting
│   └── batcher/               # Message batching
├── config/
│   └── config.yaml            # Configuration file
└── go.mod                     # Go module definition
```

## 🛠️ Installation & Setup

### Prerequisites
- Go 1.21 or higher
- Redis server
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/FOTONPHOTOS/Go_websocket_stream.git
cd Go_websocket_stream
```

2. Install dependencies:
```bash
go mod tidy
```

3. Configure the application:
```bash
cp config/config.yaml.example config/config.yaml
# Edit config.yaml with your settings
```

4. Start Redis server:
```bash
redis-server
```

5. Build and run:
```bash
go build -o websocket_engine ./cmd/main.go
./websocket_engine
```

## ⚙️ Configuration

The application uses a YAML configuration file located at `config/config.yaml`:

```yaml
exchanges:
  binance:
    enabled: true
    symbols: ["BTCUSDT", "ETHUSDT", "SOLUSDT"]
    websocket_url: "wss://stream.binance.com:9443/ws/"
  
  okx:
    enabled: true
    symbols: ["BTC-USDT", "ETH-USDT", "SOL-USDT"]
    websocket_url: "wss://ws.okx.com:8443/ws/v5/public"

redis:
  host: "localhost"
  port: 6379
  db: 0

analytics:
  enable_orderbook: true
  enable_trades: true
  enable_candles: true
  timeframes: ["1m", "5m", "15m", "1h"]
```

## 🔧 Key Components

### Exchange Connectors
- **Thread-safe WebSocket connections** with mutex protection
- **Automatic reconnection** with exponential backoff
- **Ping/pong handling** for connection health monitoring
- **Error recovery** and graceful degradation

### Analytics Engine
- **Order Book Analysis**: Real-time bid/ask spread analysis, liquidity depth calculation
- **Trade Flow Analysis**: Volume-weighted price analysis, trade size distribution
- **Candle Generation**: OHLCV candle creation from tick data across multiple timeframes
- **Pattern Detection**: Momentum and mean reversion pattern identification

### Message Broadcasting
- **Redis-based broadcasting** for scalable message distribution
- **Message batching** for optimized throughput
- **JSON serialization** with efficient data structures

## 📊 Data Output

The engine outputs structured JSON messages via Redis channels:

```json
{
  "type": "orderbook",
  "exchange": "binance",
  "symbol": "BTCUSDT",
  "timestamp": 1703123456789,
  "data": {
    "bids": [[43250.50, 1.25], [43249.75, 0.85]],
    "asks": [[43251.25, 0.95], [43252.00, 1.15]]
  }
}
```

## 🚀 Performance

- **Low Latency**: Sub-millisecond message processing
- **High Throughput**: Handles 10,000+ messages per second
- **Memory Efficient**: Optimized data structures and garbage collection
- **Concurrent Processing**: Leverages Go's goroutines for parallel processing

## 🔒 Security Features

- **Rate limiting** to prevent API abuse
- **Connection pooling** for efficient resource usage
- **Error isolation** to prevent cascade failures
- **Graceful shutdown** handling

## 🧪 Testing

Run the test suite:
```bash
go test ./...
```

Run benchmarks:
```bash
go test -bench=. ./...
```

## 📈 Monitoring

The engine provides built-in metrics:
- Connection status per exchange
- Message throughput rates
- Error rates and types
- Memory and CPU usage

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built for high-frequency trading applications
- Optimized for cryptocurrency market data
- Designed for institutional-grade reliability

---

**Note**: This is a production-ready WebSocket streaming engine designed for professional trading applications. Ensure proper testing in your environment before deploying to production.