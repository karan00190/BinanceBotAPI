# Binance Futures Testnet Trading Bot

A professional-grade Python trading bot for Binance Futures Testnet with comprehensive error handling, structured logging, and an interactive CLI interface.

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

 **Core Functionality**
-  Place MARKET and LIMIT orders on Binance Futures Testnet
-  Support for BUY and SELL sides
-  Comprehensive input validation with Pydantic
-  Structured logging to files with detailed API tracking
-  Rich error handling with meaningful messages

 **Enhanced User Experience**
-  Interactive CLI mode with step-by-step guidance
-  Command-line argument mode for scripting
-  Beautiful terminal output with Rich library
-  Real-time price display before order placement
-  Order confirmation prompts in interactive mode

 **Code Quality**
-  Clean, modular architecture with separation of concerns
-  Secure API credential management via environment variables
-  Comprehensive documentation and type hints
-  Production-ready error handling
-  Detailed logging for debugging and auditing

## Project Structure

```
trading_bot/
├── bot/
│   ├── __init__.py          # Package initialization
│   ├── client.py            # Binance API client wrapper
│   ├── orders.py            # Order placement logic
│   ├── validators.py        # Input validation with Pydantic
│   └── logging_config.py    # Logging configuration
├── cli.py                   # CLI entry point with Typer
├── requirements.txt         # Python dependencies
├── .env.example            # Example environment variables
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## Prerequisites

- Python 3.8 or higher
- Binance Futures Testnet account
- API credentials from Binance Futures Testnet

## Setup Instructions

### 1. Register for Binance Futures Testnet

1. Visit [Binance Futures Testnet](https://testnet.binancefuture.com/)
2. Sign up for a testnet account
3. Generate API credentials (API Key and Secret Key)

### 2. Clone or Download the Project

```bash
# If using git
git clone <repository-url>
cd trading_bot

# Or extract from zip
unzip trading_bot.zip
cd trading_bot
```

### 3. Install Dependencies

```bash
# Create a virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 4. Configure API Credentials

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Edit `.env` and add your credentials:

```env
BINANCE_TESTNET_API_KEY=your_actual_api_key_here
BINANCE_TESTNET_API_SECRET=your_actual_secret_key_here
```

 **Important**: Never commit your `.env` file to version control!

### 5. Test Connection

Verify your setup is working:

```bash
python cli.py test-connection
```

You should see:
```
✓ Connection successful!
✓ Account verified!
```

## Usage

The bot supports two modes: **Interactive Mode** and **Command-Line Mode**.

### Interactive Mode (Recommended for Beginners)

Launch the interactive interface with guided prompts:

```bash
python cli.py interactive
```

This will guide you through:
1. Symbol selection with validation
2. Current price display
3. Order side (BUY/SELL)
4. Order type (MARKET/LIMIT)
5. Quantity input with validation
6. Price input for LIMIT orders
7. Order confirmation before execution

### Command-Line Mode (For Scripting)

Place orders directly via command-line arguments:

#### Market Order Examples

**Buy Market Order:**
```bash
python cli.py order \
  --symbol BTCUSDT \
  --side BUY \
  --type MARKET \
  --quantity 0.001
```

**Sell Market Order:**
```bash
python cli.py order -s ETHUSDT --side SELL -t MARKET -q 0.01
```

#### Limit Order Examples

**Buy Limit Order:**
```bash
python cli.py order \
  --symbol BTCUSDT \
  --side BUY \
  --type LIMIT \
  --quantity 0.001 \
  --price 45000
```

**Sell Limit Order:**
```bash
python cli.py order -s ETHUSDT --side SELL -t LIMIT -q 0.01 -p 3500
```

### Command Reference

```bash
# Place an order
python cli.py order --help

# Interactive mode
python cli.py interactive

# Test connection
python cli.py test-connection

# Show version
python cli.py version
```

### Command-Line Arguments

| Argument | Short | Required | Description |
|----------|-------|----------|-------------|
| `--symbol` | `-s` | Yes | Trading pair (e.g., BTCUSDT, ETHUSDT) |
| `--side` | - | Yes | Order side: BUY or SELL |
| `--type` | `-t` | Yes | Order type: MARKET or LIMIT |
| `--quantity` | `-q` | Yes | Order quantity (must be > 0) |
| `--price` | `-p` | For LIMIT | Limit price (required for LIMIT orders) |
| `--log-level` | - | No | Logging level (default: INFO) |

## Validation Rules

The bot validates all inputs before placing orders:

### Symbol Validation
- Must be uppercase
- Must end with "USDT"
- Must exist on Binance Futures Testnet
- Examples: BTCUSDT, ETHUSDT, BNBUSDT

### Side Validation
- Must be either "BUY" or "SELL"
- Case-insensitive (converted to uppercase)

### Order Type Validation
- MARKET: Executes immediately at current price
- LIMIT: Executes at specified price or better
- LIMIT orders require a price parameter

### Quantity Validation
- Must be a positive number (> 0)
- Supports decimal values (e.g., 0.001)

### Price Validation (LIMIT orders only)
- Must be a positive number (> 0)
- Supports decimal values

## Output Examples

### Successful Market Order

```
============================================================
ORDER REQUEST SUMMARY
============================================================
Symbol      BTCUSDT
Side        BUY
Type        MARKET
Quantity    0.001
============================================================

Current market price for BTCUSDT: $96,234.50

============================================================
✓ ORDER EXECUTED SUCCESSFULLY
============================================================
Order ID         12345678
Symbol           BTCUSDT
Status           FILLED
Side             BUY
Type             MARKET
Quantity         0.001
Executed Qty     0.001
Avg Price        96234.50
Total Value      96.23
Time In Force    GTC
Update Time      1707753600000
============================================================
```

### Successful Limit Order

```
============================================================
ORDER REQUEST SUMMARY
============================================================
Symbol      ETHUSDT
Side        SELL
Type        LIMIT
Quantity    0.01
Price       3500
============================================================

Current market price for ETHUSDT: $3,456.78

============================================================
✓ ORDER EXECUTED SUCCESSFULLY
============================================================
Order ID         87654321
Symbol           ETHUSDT
Status           NEW
Side             SELL
Type             LIMIT
Quantity         0.01
Price            3500.00
Executed Qty     0
Time In Force    GTC
Update Time      1707753700000
============================================================
```

## Logging

All operations are logged to files in the `logs/` directory:

- **File Format**: `trading_bot_YYYYMMDD_HHMMSS.log`
- **Log Levels**: DEBUG, INFO, WARNING, ERROR, CRITICAL
- **Contents**:
  - API requests and responses
  - Order execution details
  - Errors and exceptions
  - Validation failures

### Example Log Entry

```
2024-02-12 14:30:45 | INFO     | TradingBot | execute_order:45 | Placing MARKET BUY order for BTCUSDT
2024-02-12 14:30:45 | DEBUG    | TradingBot | _make_request:123 | Making POST request to /fapi/v1/order
2024-02-12 14:30:46 | DEBUG    | TradingBot | _make_request:145 | Response status: 200
2024-02-12 14:30:46 | INFO     | TradingBot | place_order:234 | Order placed successfully. Order ID: 12345678
```

## Error Handling

The bot handles various error scenarios gracefully:

### Invalid API Credentials
```
Client Error: API credentials not found. Please set BINANCE_TESTNET_API_KEY 
and BINANCE_TESTNET_API_SECRET in .env file
```

### Invalid Symbol
```
API Error -1121: Invalid symbol.
```

### Insufficient Balance
```
API Error -2019: Margin is insufficient.
```

### Network Issues
```
Network Error: Connection error - please try again
```

### Validation Errors
```
Validation Error:
  • quantity: Input should be greater than 0
  • price: LIMIT orders require a price parameter
```

## Architecture

### Client Layer (`bot/client.py`)
- Handles all API communication
- Manages authentication and signatures
- Implements retry logic and error handling
- Provides methods for orders, account info, and market data

### Order Layer (`bot/orders.py`)
- Orchestrates order execution
- Formats and displays order information
- Handles order-specific business logic

### Validation Layer (`bot/validators.py`)
- Validates all user inputs
- Uses Pydantic for type safety
- Provides clear error messages

### Logging Layer (`bot/logging_config.py`)
- Configures structured logging
- Separate file and console handlers
- Automatic log file management

### CLI Layer (`cli.py`)
- Provides user interface
- Handles command-line parsing
- Manages interactive workflows

## Security Best Practices

1. **Never commit `.env` file** - Contains sensitive API credentials
2. **Use testnet only** - This bot is designed for testnet use only
3. **API key permissions** - Ensure API keys have minimal required permissions
4. **Secure storage** - Store API credentials securely
5. **Regular rotation** - Rotate API keys periodically

## Troubleshooting

### "API credentials not found"
- Ensure `.env` file exists in project root
- Verify credentials are correctly set in `.env`
- Check for extra spaces or quotes in `.env`

### "Connection timeout"
- Check your internet connection
- Verify testnet URL is accessible
- Try increasing timeout in client.py

### "Invalid symbol"
- Ensure symbol format is correct (e.g., BTCUSDT)
- Verify symbol exists on Binance Futures Testnet
- Symbol must end with "USDT"

### "Margin is insufficient"
- You need testnet funds in your account
- Visit testnet faucet to get test USDT
- Check your available balance

## Development

### Adding New Order Types

To add support for additional order types (STOP_MARKET, STOP_LIMIT, etc.):

1. Update `validators.py` to include new order type in validation
2. Add order type logic in `orders.py`
3. Update CLI help text and examples
4. Add tests for new functionality

### Extending the Client

The `BinanceClient` class can be extended with additional methods:

```python
def get_open_orders(self, symbol: Optional[str] = None):
    """Get all open orders."""
    params = {}
    if symbol:
        params['symbol'] = symbol
    return self._make_request("GET", "/fapi/v1/openOrders", params=params, signed=True)
```

## Testing

### Manual Testing Checklist

-  Place a MARKET BUY order
-  Place a MARKET SELL order
-  Place a LIMIT BUY order
-  Place a LIMIT SELL order
-  Test with invalid symbol
-  Test with invalid quantity (negative/zero)
-  Test LIMIT order without price
-  Test connection with invalid credentials
-  Verify logs are created correctly

### Sample Test Orders

```bash
# Market orders
python cli.py order -s BTCUSDT --side BUY -t MARKET -q 0.001
python cli.py order -s ETHUSDT --side SELL -t MARKET -q 0.01

# Limit orders
python cli.py order -s BTCUSDT --side BUY -t LIMIT -q 0.001 -p 45000
python cli.py order -s ETHUSDT --side SELL -t LIMIT -q 0.01 -p 3500
```

## Assumptions

1. **Testnet Environment**: Bot is designed exclusively for Binance Futures Testnet
2. **USDT-M Futures**: Supports USDT-margined futures contracts only
3. **Network Connectivity**: Assumes stable internet connection
4. **Python Environment**: Requires Python 3.8+ with pip installed
5. **API Permissions**: Assumes API keys have trading permissions enabled

## Future Enhancements

Potential features for future versions:

- [ ] Support for STOP_MARKET and STOP_LIMIT orders
- [ ] OCO (One-Cancels-Other) orders
- [ ] Position management (view, modify, close)
- [ ] Real-time order status tracking
- [ ] Order history and reporting
- [ ] Risk management features
- [ ] Backtesting capabilities
- [ ] Multi-symbol trading strategies
- [ ] Web-based dashboard
- [ ] Telegram notifications

## License

MIT License - See LICENSE file for details

## Support

For issues, questions, or contributions:

1. Check the troubleshooting section
2. Review the logs in the `logs/` directory
3. Open an issue on GitHub
4. Refer to [Binance Futures API Documentation](https://binance-docs.github.io/apidocs/futures/en/)

## Acknowledgments

- [Binance Futures API](https://binance-docs.github.io/apidocs/futures/en/)
- [python-binance](https://github.com/sammchardy/python-binance)
- [Typer](https://typer.tiangolo.com/)
- [Rich](https://rich.readthedocs.io/)
- [Pydantic](https://docs.pydantic.dev/)

---

** Disclaimer**: This bot is for educational purposes and testnet use only. Always test thoroughly before using any trading bot with real funds. Trading involves risk.
