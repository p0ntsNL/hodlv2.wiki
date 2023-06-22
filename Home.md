Welcome to the HODLv2 wiki!

### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Installation) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration) · [Releases](https://github.com/p0ntsNL/hodlv2/wiki/Releases)

# The Story

I've tried many ways to increase the balance of my crypto portfolio without too much risk for quite some time now, i've used numerous trading bots, algorithms and premium signal services... and in the end I was always on the losing side. Eventually I thought of a simple mechanism myself, inspired by HODL (Hold On For Dear Life).

The idea is pretty simple, and you should only be asking yourself one question: Which cryptocurrencies do I believe in for the long term, which cryptocurrencies are or would be in my HODL portfolio anyway, regardless of the market’s state? Those cryptocurrencies are the ones you should be trading with HODLv2.

You should only configure your bot with cryptocurrencies you believe in, because then you don’t mind holding this cryptocurrency in your portfolio if the market turns bearish (for a longer period of time). HODLing trades in loss would be exactly the same as directly adding it to your HODL portfolio and wait for the price to rise again, but then without the possibility to increase its value. Therefore, we do not use stoploss to accept losses, instead we embrace the bear market and wait for the bot to sell in profit when it can.

# How does it look?

![<img src="https://user-images.githubusercontent.com/25501135/215349078-61e46196-ecf3-464f-80ee-530f95148513.png">](https://user-images.githubusercontent.com/25501135/215349078-61e46196-ecf3-464f-80ee-530f95148513.png)

# How does it work?

![HODLv2 flowchart](https://user-images.githubusercontent.com/25501135/213145451-2a446a40-5ea4-4064-975a-7436abf7425f.svg)

## START

### Load libraries

The bot requires a few extra none default python libraries for several use cases:

```
ccxt       # Crypto exchange trading library
requests   # HTTP library
pymongo    # MongoDB interaction tool
pyyaml     # yaml framework
schema     # yaml config validator
```

These libraries are loaded into the bot on startup, and some of them are reloaded on every iteration (cycle).

### Load configuration

The `config.yaml` file is loaded into the bot upon startup.

It also reloads on every iteration, therefore updates to the configuration will be taken into account automatically on each new iteration. **This way the bot does not have to be restarted on config changes.**

### Configure logging

All bot actions are logged to `hodlv2/hodlv2.log` through the logging facility.

The loglevel is configurable through `LoggingSettings`.

The logging is automatically rotated at midnight, therefore if you are looking for logs of previous days you will have to check a specific logfile.

```
hodlv2.log                          # active logfile
hodlv2.log.<year>-<month>-<day>     # previous logfile
```

The default logfile `backupCount` is `30`, which means logfiles are kept for `30 days`.
The INFO loglevel logs about `1.25MB` per market, which means that if you've configured `10` markets you will need around `400MB` of storage for the logging.

```10 * 1.25MB * 30 = 375MB```

Please keep in mind that the `DEBUG` level requires even more storage. If you would like to use less storage you should choose the `ERROR` loglevel to see only the `ERROR` and `CRITICAL` logs.

### Configure notifications

The bot can send push notifications to your (mobile) devices through any of the supported providers.

Supported providers:
* [Pushover](https://pushover.net)
* [Pushbullet](https://pushbullet.com)

The bot sends trade and profit updates.

### Load configuration

## VALIDATE VERSION

To encourage everyone to run the latest version of HODLv2, the installed version is checked against the latest GitHub release upon startup.

If the installed version is not equal to the most recent release version, the bot is stopped.

If you've cloned the code through git as stated in the [install documentation](https://github.com/p0ntsNL/hodlv2/wiki/Install), all you have to run is `git pull` from the hodlv2 directory to upgrade to the latest version. After that, you can run the bot again.

## VALIDATE CONFIG

The configuration in `config.yaml` is validated by the `schema` library.

It basically validates whether or not the configuration file is constructed in a way so that it is valid for inclusion.

## LOAD CONFIG

After validation, the bot iterating begins.

The configuration file (config.yaml) is loaded and the bot can proceed its work.

## EXCHANGE DATA

Several API calls are done towards the exchange to retrieve a number of different data sets to be used by the bot in each iteration.

### Get open orders

A list of open orders is retrieved from the exchange, this list is used for:

* CRITERIA: Max trades check
* CRITERIA: Open orders check

### Get closed orders

A list of recently closed orders is retrieved from the exchange, this list is used for:

* CHECK PROFITS: Check closed orders

### Get balances

A list of all balances across the account is retrieved from the exchange, this list is used for:

* CRITERIA: Balance check

### Get ticker data

A list of ticker data is retrieved from the exchange, this list is used for:

* CRITERIA: Trade value check
* CRITERIA: Next price reset check
* INITIATE TRADE: Initiate market open order
* INITITATE TRADE: Initiate limit close order

## CRITERIA

### Balance check

Checks whether or not the balance is sufficient for the upcoming trade.

If the balance is not sufficient, the trade will not go through.

### Max trades check

Checks if the open order count is higher than the maximum allowed trades for the market.

If the count is equal or higher than the maximum allowed trades, the trade will not go through.

### Trade value check

Checks if the trade value configured in config.yaml is equal or more than the minimum required trade value for this specific market.

If the trade value is not big enough, the trade will not go through.

### Next trade price reset check

Checks whether or not the next trade price is reached.

If the next trade price is reached, together with all the above (balance/max trades/trade value)... a new order will be initiated.

### Open orders check

Checks if there are any open orders.

If there are no open orders found, together with all the above (balance/max trades/trade value)... a new order will be initiated.

## INITIATE TRADE

### Initiate market open order

To enter the trade, a market order is created.

* Market: BotSettings
* Side: `BotSettings[market]["Side"]`
* Trade value: `BotSettings[market]["TradeValue"]`

Note: This market order is only initiated, when either the "Next trade price check" or the "Open orders check" criteria is met.

### Initiate limit close order

Right after the market order, an opposing limit order is created.

* Market: BotSettings
* Side: Opposing side of `BotSettings[market]["Side"]`
* Trade value: The value used by the market entry.
* Price: Market entry price + `BotSettings[market]["PercClose"]`%

Note: This limit order is only initiated, when the market order was successfully made.

### Save data to database

The data is saved into the database for data persistence, so whenever the bot is (re)started it can proceed where it was left the last time.

### Send push notifications

If a push notification provider is configured and enabled, the system will push detailed trade notifications to your (mobile) devices.

<img src="https://user-images.githubusercontent.com/25501135/213141191-94cb53a5-74d2-41f5-846d-66a8a7d1d8eb.png" height="50%" width="50%">

## CHECK PROFITS

### Check closed orders

The closed orders are checked on their status, whenever they've been successfully closed the bot can start calculating profits.

### Calculate profit and fees

Profit calculation is done after a successful trade.

Profit (ProfitIn) can be taken in either base or quote currency, most of the time quote currency is used.

Quote profit calculation:
```(close_order["filled"] * close_order["price"]) - open_order["cost"]```

Base profit calculation:
```open_order["filled"] - close_order["filled"]```

The fees are NOT subtracted from the profit, but get listed separately in the profit messages in both the logging and push. This is due to each exchange using their own way of spending and calculating fees. Binance for example uses their own BNB token to pay for fees.

### Save data to database

The data is saved into the database for data persistence, this allowed aggregate calculations on profit and fees to be made.

### Send push notifications

If a push notification provider is configured, the system will push detailed profit notifications to your (mobile) devices.

<img src="https://user-images.githubusercontent.com/25501135/213178673-6fd70563-2af9-47d5-adbe-b9e87a55869a.png" width="50%" height="50%">

## RESET

At the end of each iteration, the bot resets itself by sleeping for a dynamic amount of seconds based on the amount of markets configured. This is to make sure the bot is not reaching rate-limits on the exchange it trades on.

```amount_of_markets * 10```

During this sleeping period, it is also the best time to stop the bot if you ever want to, so it is not in the middle of a trade when you make it stop.