### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Install) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration)

The configuration of HODLv2 is very easy and straight forward, we intent to keep it this way.

The configuration is hold by the `config/config.yaml` file, and can be changed at any time with your favorite (text) editor. Check the [installation](https://github.com/p0ntsNL/hodlv2/wiki/Install) guide for more information.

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