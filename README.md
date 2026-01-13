# Go WebSocket Trading Stream

A real-time trading data streaming server built with Go, using WebSockets to broadcast mock cryptocurrency trade data.

## Features

- 🔄 Real-time WebSocket connection for streaming trade data
- 💹 Mock cryptocurrency trading data generation
- 📊 Multiple trading pairs (BTC, ETH, LTC, XRP, ADA, DOGE)
- ⚡ Fast and lightweight using Gin framework
- 🔌 WebSocket implementation with Gorilla WebSocket

## Technologies Used

- **Go** - Programming language
- **Gin** - HTTP web framework
- **Gorilla WebSocket** - WebSocket implementation

## Project Structure

```
go-socket/
├── main.go      # Main application with WebSocket handler
├── go.mod       # Go module dependencies
├── go.sum       # Dependency checksums
└── README.md    # Project documentation
```

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd go-socket
```

2. Install dependencies:

```bash
go mod download
```

## Usage

1. Start the server:

```bash
go run main.go
```

2. The server will start on `http://localhost:8080`

3. Connect to the WebSocket endpoint:

```
ws://localhost:8080/ws/trades
```

## WebSocket Endpoint

### `GET /ws/trades`

Establishes a WebSocket connection and streams mock trading data.

**Response Format:**

```json
{
  "topic": "TRADE",
  "symbol": "MULTI",
  "data": [
    {
      "symbol": "BTC_USDT",
      "tradeId": "123456",
      "price": "50123.45",
      "size": "2.3456",
      "side": "BUY",
      "timestamp": 1705075200000
    }
  ],
  "timestamp": 1705075200000
}
```

**Data Fields:**

- `topic`: Message type (always "TRADE")
- `symbol`: Trading symbol group (always "MULTI")
- `data`: Array of trade objects
  - `symbol`: Trading pair (e.g., BTC_USDT, ETH_USDT)
  - `tradeId`: Unique trade identifier
  - `price`: Trade execution price
  - `size`: Trade volume
  - `side`: Trade direction (BUY or SELL)
  - `timestamp`: Unix timestamp in milliseconds
- `timestamp`: Message timestamp in milliseconds

## Testing the WebSocket

You can test the WebSocket connection using various methods:

### Using JavaScript in Browser Console

```javascript
const ws = new WebSocket("ws://localhost:8080/ws/trades");

ws.onopen = () => {
  console.log("Connected to WebSocket");
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log("Received:", data);
};

ws.onerror = (error) => {
  console.error("WebSocket Error:", error);
};

ws.onclose = () => {
  console.log("WebSocket connection closed");
};
```

### Using `websocat` CLI tool

```bash
websocat ws://localhost:8080/ws/trades
```

### Using `wscat` CLI tool

```bash
wscat -c ws://localhost:8080/ws/trades
```

## Data Generation

The server generates mock trading data with the following characteristics:

- **Supported Trading Pairs**: BTC_USDT, ETH_USDT, LTC_USDT, XRP_USDT, ADA_USDT, DOGE_USDT
- **Update Frequency**: Every 1 second
- **Trades per Message**: Random 1-10 trades
- **Price Movement**: Random fluctuation of ±10 units from last price
- **Starting Price**: 50000.0

## Configuration

You can modify the following variables in `main.go`:

- `symbols`: Array of trading pairs
- `lastPrice`: Initial price for trades
- Update frequency: Change `time.Sleep(1 * time.Second)` duration
- Port: Change `:8080` in `r.Run(":8080")`

## Dependencies

```go
github.com/gin-gonic/gin
github.com/gorilla/websocket
```

## Development

To run in development mode with auto-reload, you can use tools like:

```bash
# Using air (install: go install github.com/cosmtrek/air@latest)
air
```

## License

MIT License - feel free to use this project for learning and development purposes.

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## Acknowledgments

Built as part of the Gentleman Programming Go learning series.
