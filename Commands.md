> In case you locked yourself out of your server, IPGB comes with some useful commands

***

## Serverside

|        Command       |        Arguments        |                     Purpose                     |
|:--------------------:|:-----------------------:|:-----------------------------------------------:|
|   IPGB_createDebug   |           ---           | Creates a Debug File (Data/IPGB/data/debug.txt) |
|   IPGB_resetConfig   |           ---           |     Resets the config to the default values     |
|   IPGB_updateCheck   |           ---           |            Checks for Script updates            |
| IPGB_InvertWhitelist |   `bool` (true/false)   |   Inverts the Whitelist (Whitelist->Blacklist)  |
|    IPGB_KickBadIPs   |    `bool` (true/false)  |             Kick "Bad" (Local) IPs?             |
|  IPGB_WhitelistAddCC | `cc` (Country Iso Code) |            Whitelists a Country Code            |
| IPGB_WhitelistAddSID |    `sid` (SteamID32) [**Set it between two "**]    |              Whitelists a SteamID32             |
|  IPGB_WhitelistRemCC |  `cc`(Country Iso Code) |    Removes a Country Code from the Whitelist    |
| IPGB_WhitelistRemSID |    `sid` (SteamID32) [**Set it between two "**]   |      Removes a SteamID32 from the Whitelist     |

***

## Clientside

|  Command  | Arguments |        Purpose       |
|:---------:|:---------:|:--------------------:|
| IPGB_Menu |     -     | Opens the Admin Menu |

|  Chat-Command  | Arguments |        Purpose       |
|:---------:|:---------:|:--------------------:|
| !ipgb |     -     | Opens the Admin Menu |