### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Installation) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration)

# Configuration

The configuration of HODLv2 is very easy and straight forward, we intent to keep it this way.

## config.py

The web-interface, MongoDB and logging configuration is hold by the `config.py` file which is located in the HODLv2 directory... most average users should not touch this file unless they know what they are doing.

Updating this file is for advanced users only, changes to the file are not picked up automatically and require a restart of either the bot or the web-interface.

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

## Configuration through the web-interface

The exchange, bot and pushover settings can be updated through the web-interface.

Changes to the configuration are automatically picked up by the bot, no restart is required.

## Configuration properties

### Exchange settings

HODLv2 needs certain permissions to be able to trade on your behalve, below are the requirements:

* It needs to be able to query your balances
* It needs to be able to query open and closed orders
* It needs to be able to initiate orders
* It does **NOT** require withdrawal access, please do **NOT** enable this!

Please make sure to set the required permissions on your API keys before adding them to HODLv2.

Note: It is recommended to use the IP whitelist option if your desired exchange allows this. Refer to the exchange API documentation for more information about this.

<img width="513" alt="Screenshot 2023-01-29 at 19 43 55" src="https://user-images.githubusercontent.com/25501135/215348688-573063b5-0276-4f61-b16a-28f19f6c99ec.png">

#### Exchange

The name of the exchange which has to be listed in the [supported exchanges](https://github.com/ccxt/ccxt/#supported-cryptocurrency-exchange-markets) list of ccxt.

Example: `kraken` or `binance`

#### API key

The API key of your desired exchange. (Never share this with anyone)

#### API secret

The API secret of your desired exchange. (Never share this with anyone)

#### API password

Some exchanges require an additional password to be set like Coinbase and Okex, otherwise you can just leave this empty.

### Pushover settings

Pushover makes it easy to get real-time notifications on your Android, iPhone, iPad, and Desktop (Android Wear and Apple Watch, too!)

<img width="512" alt="Screenshot 2023-01-29 at 19 44 57" src="https://user-images.githubusercontent.com/25501135/215348743-3f07edb2-9499-4b9e-87a3-e38759c90290.png">

#### Enabled

Options: `true` or `false`
Default: `false`

Whether or not Pushover should be enabled.

#### User key & App token

For more information on how to create and receive Pushover API keys, please head over to their [support](https://support.pushover.net/i175-how-do-i-get-an-api-or-application-token) website.

### Bots

#### Market

The market the bot should trade on.

#### Side

The side the bot should trade on.

This should normally always be `buy`, that's what we believe in right...?

#### Max trades

The amount of open orders a market can have before it will pause and wait for the open orders to close (in profit) before initiating any new trades.

#### Trade value

The amount of trade value (in quote) to use per trade.

Example:
* BTC/USD
* `50` = 50 USD

#### Perc open

The percentage the next order should be set away from the entry, e.g. the percentage between entry and the next trade.

Example:
* `1` = 1%
* Market entry: 10.000
* Next trade:   9900

#### Perc close

The percentage the closing order of a new trade should be set away from the entry, e.g. the percentage of profit you would like to receive per trade.

Example:
* `1` = 1%
* Market entry: 10.000
* Limit close:  10.100

#### Take profit in

HODLv2 allows you to take profit in either the base or quote currency.

BTC/USD example:

* `BTC` = base
* `USD` = quote

Configure `BTC` to receive profits in `BTC`, configure `USD` to receive profits in `USD`.

Please keep in mind that you can only compound (increase trade value over time) while taking profit in quote currency.

#### Reset next trade price after

Default: `0`

This field represents the amount of days to wait for a next trade price reset.

Sometimes it can happen that the bot is stuck between selling the outstanding open orders, and initiating new orders because the next trade price is not reached yet due to flat market conditions. To make sure this does not happen for a longer period of time, you can reset the next trade price to force the bot to buy immediately.

For example, if you configure `ResetNextTradePrice` to `1`, the bot will reset the next trade price 24 hours after the latest trade, forcing the bot to initiate a new trade immediately.