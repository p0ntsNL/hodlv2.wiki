Welcome to the HODLv2 wiki!

# The Story

I've tried many ways to increase the balance of my crypto portfolio without too much risk for quite some time now, i've used numerous trading bots, algorithms and premium signal services... and in the end I was always on the losing side. Eventually I thought of a simple mechanism myself, inspired by HODL (Hold On For Dear Life).

The idea is pretty simple, and you should only be asking yourself one question: Which cryptocurrencies do I believe in for the long term, which cryptocurrencies are or would be in my HODL portfolio anyway, regardless of the market’s state? Those cryptocurrencies are the ones you should be trading with HODLv2.

You should only configure your bot with cryptocurrencies you believe in, because then you don’t mind holding this cryptocurrency in your portfolio if the market turns bearish (for a longer period of time). HODLing trades in loss would be exactly the same as directly adding it to your HODL portfolio and wait for the price to rise again, but then without the possibility to increase its value. Therefore, we do not use stoploss to accept losses, instead we embrace the bear market and wait for the bot to sell in profit when it can.

# How does it work?

![HODLv2 flowchart](https://user-images.githubusercontent.com/25501135/212938149-fdf7da6b-4d9e-4ba0-90d7-67193b15c076.svg)

## START

### Load libraries

### Load configuration

### Configure logging

### Configure notifications

### Load configuration

## VALIDATE VERSION

To encourage everyone to run the latest version of HODLv2, the installed version is checked against the latest GitHub release upon startup.

If the installed version is not equal to the most recent release version, the bot is stopped.

If you've cloned the code through git as stated in the [install documentation](https://github.com/p0ntsNL/hodlv2/wiki/Install), all you have to run is `git pull` from the hodlv2 directory to upgrade to the latest version. After that, you can run the bot again.

## VALIDATE CONFIG

## LOAD CONFIG

## EXCHANGE DATA

### Get open orders

### Get closed orders

### Get balances

### Get ticker data

## CRITERIA

### Balance check

### Max trades check

### Trade value check

### Next price reset check

### Open orders check

## INITIATE TRADE

### Initiate market open order

### Initiate limit close order

### Save data to database

### Send push notifications

## CHECK PROFITS

### Check closed orders

### Calculate profit and fees

### Save data to database

### Send push notifications

## RESET

At the end of each iteration, the bot resets itself by sleeping for a dynamic amount of seconds based on the amount of markets configured. This is to make sure the bot is not reaching rate-limits on the exchange it trades on.

```amount_of_markets * 10```

During this sleeping period, it is also the best time to stop the bot if you ever want to, so it is not in the middle of a trade when you make it stop.