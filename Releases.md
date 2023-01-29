### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Installation) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration) · [Releases](https://github.com/p0ntsNL/hodlv2/wiki/Releases)

# Releases

## 29/01/2023 - HODLv2 2023.2: Webinterface v1

### New

- Initial release of HODLv2 web.
- Version check upon startup to inform users if new version is available.
- Exchange, Pushover and bot configuration is now done through the webinterface, conversion is automatically done upon bot startup.
- Config validation is now done upon changing configuration through web.
- Logging is now available through the webinterface.
- Installation and confirmation guides are updated for web.
- Added CONTRIBUTING.md
- Updated LICENSE
- Donation information is now added to the README.md
- Ubuntu/Debian: systemd example files are added to the root of the repository, documentation can be found [here](https://github.com/p0ntsNL/hodlv2/wiki/Installation-%7C-Ubuntu-&-Debian#start-the-bot-with-systemd).

### Fixes

- All code is now checked with black, isort and pylint.
- Improved logging; less data stored, readability, updated trades and profit messages
- The bot no longer exit's on critical failures, instead a health check feature is build in to correspond with the webinterface.
- Coinbase: min_trade_value NoneType error fixed (Thanks RJ)
- Removed locally saved crypto icons images, now using a public API instead
- Remove vendor files, use CDN instead.
- MongoDB find and count_documents queries updated to support latest version.
- Fixed a bug where the bot would make one extra trade after hitting the max trades threshold (Thanks Dennis)

## 05/01/2023 - HODLv2 2023.1: Initial release