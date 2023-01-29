### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Installation) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration)

# Configuration

The configuration of HODLv2 is very easy and straight forward, we intent to keep it this way.

The web-interface, MongoDB and logging configuration is hold by the `config.py` file, and can be changed at any time with your favorite (text) editor. 
Updating this configuration file is for advanced users only.
```
# MongoDB host settings  (default: 127.0.0.1:27017)
MONGODB_HOST = "127.0.0.1"
MONGODB_PORT = 27017

# Webinterface settings (default: 0.0.0.0:8080)
WEB_HOST = "0.0.0.0"
WEB_PORT = 8080
WEB_FLASK_SECRET = "update-this-secret-for-session-security"

# Logging settings
LOGLEVEL = "INFO"
```

If you are configuring HODLv2 for the first time, you need to copy `config/config.example.yaml` to `config/config.yaml` first.

Changes to the configuration file are automatically picked up by the bot, no restart is required.

# Configuration structure

```
ExchangeSettings:
  Exchange: ""
  ExchangeKey: ""
  ExchangeSecret: ""
  ExchangePassword: ""

BotSettings:
  BTC/USD:
    Side: ""
    MaxTrades: 
    TradeValue: 
    PercOpen: 
    PercClose: 
    TakeProfitIn: ""
    ResetNextTradePrice: 
  DOT/USD:
    Side: ""
    MaxTrades: 
    TradeValue: 
    PercOpen: 
    PercClose: 
    TakeProfitIn: ""
    ResetNextTradePrice:
  EWT/USD:
    Side: ""
    MaxTrades: 
    TradeValue: 
    PercOpen: 
    PercClose: 
    TakeProfitIn: ""
    ResetNextTradePrice: 
  LINK/USD:
    Side: ""
    MaxTrades: 
    TradeValue: 
    PercOpen: 
    PercClose: 
    TakeProfitIn: ""
    ResetNextTradePrice: 

MongoDbSettings:
  Host: ""
  Port:

PushoverSettings:
  PushoverEnabled: ""
  PushoverUserKey: ""
  PushoverAppToken: ""

LoggingSettings:
  LogLevel: ""
```

# Configuration properties

## ExchangeSettings

HODLv2 needs certain permissions to be able to trade on your behalve, below are the requirements:

* It needs to be able to query your balances
* It needs to be able to query open and closed orders
* It needs to be able to initiate orders
* It does **NOT** require withdrawal access, please do **NOT** enable this!

Please make sure to set the required permissions on your API keys before adding them to HODLv2.

Note: It is recommended to use the IP whitelist option if your desired exchange allows this. Refer to the exchange API documentation for more information about this.

### Exchange

The name of the exchange which has to be listed in the [supported exchanges](https://github.com/ccxt/ccxt/#supported-cryptocurrency-exchange-markets) list of ccxt.

Example: `kraken` or `binance`

### ExchangeKey

The API key of your desired exchange. (Never share this with anyone)

### ExchangeSecret

The API secret of your desired exchange. (Never share this with anyone)

### ExchangePassword

Some exchanges require an additional password to be set like Coinbase and Okex, otherwise you can just leave this empty.

## BotSettings

### Side

The side the bot should trade on.

This should normally always be `buy`, that's what we believe in right...?

### MaxTrades

The amount of open orders a market can have before it will pause and wait for the open orders to close (in profit) before initiating any new trades.

### TradeValue

The amount of trade value (in quote) to use per trade.

Example:
* BTC/USD
* `50` = 50 USD

### PercOpen

The percentage the next order should be set away from the entry, e.g. the percentage between entry and the next trade.

Example:
* `1` = 1%
* Market entry: 10.000
* Next trade:   9900

### PercClose

The percentage the closing order of a new trade should be set away from the entry, e.g. the percentage of profit you would like to receive per trade.

Example:
* `1` = 1%
* Market entry: 10.000
* Limit close:  10.100


### TakeProfitIn

HODLv2 allows you to take profit in either the base or quote currency.

BTC/USD example:

* `BTC` = base
* `USD` = quote

Configure `BTC` to receive profits in `BTC`, configure `USD` to receive profits in `USD`.

Please keep in mind that you can only compound (increase trade value over time) while taking profit in quote currency.

### ResetNextTradePrice

Default: `0`

This field represents the amount of days to wait for a next trade price reset.

Sometimes it can happen that the bot is stuck between selling the outstanding open orders, and initiating new orders because the next trade price is not reached yet due to flat market conditions. To make sure this does not happen for a longer period of time, you can reset the next trade price to force the bot to buy immediately.

For example, if you configure `ResetNextTradePrice` to `1`, the bot will reset the next trade price 24 hours after the latest trade, forcing the bot to initiate a new trade immediately.

## MongoDbSettings

### Host

Default: `localhost`

The host MongoDB is running on.

Note: Only change this when you know what you are doing.

### Port

Default: `27017`

The port MongoDB is running on.

Note: Only change this when you know what you are doing.

## PushoverSettings

Pushover makes it easy to get real-time notifications on your Android, iPhone, iPad, and Desktop (Android Wear and Apple Watch, too!)

### PushoverEnabled

Default: `false`

Whether or not Pushover should be enabled.

### PushoverUserKey & PushoverAppToken

For more information on how to create and receive Pushover API keys, please head over to their [support](https://support.pushover.net/i175-how-do-i-get-an-api-or-application-token) website.

## LoggingSettings

### LogLevel

Default: `INFO`

The loglevel decides which logs are send towards the locally saved logfile.

#### DEBUG

Receive all logging.

Detailed information, typically of interest only when diagnosing problems.

#### INFO (default)

Receive INFO, WARNING, ERROR and CRITICAL logging.

Confirmation that things are working as expected.

Example: `2023-01-18 14:46:44,541 | INFO | BTC/USD | OK: Next trade price reset is not required, next reset at 18-01-2023 16:34.`

#### WARNING

Receive WARNING, ERROR and CRITICAL logging.

An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘trade stopped’). The software is still working as expected.

Example: `2023-01-18 12:26:73,682 | INFO | BTC/USD | Unable to retrieve open order details, trying again...`

#### ERROR

Receive ERROR and CRITICAL logging.

Due to a more serious problem, the software has not been able to perform some function.

Example: `2023-01-16 09:09:44,746 | ERROR | DOT/USD: Unable to retrieve order data from exchange.`

#### CRITICAL

Receive CRITICAL logging only.

A serious error, indicating that the program itself may be unable to continue running.

Example: `2023-01-17 12:11:31,001 | CRITICAL | Bot stopped! Configuration is not valid.`