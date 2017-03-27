## Files&Folders

> Folders (relative to [IPGB-folder]/lua)

| Name      | Content | Extra |
| :-------------: |:-------------:|:-----:|
| autorun | Client: cl_ipgb_initlua Server: sv_ipgb_init.lua | Core Folders |
| ipgb | sv_config.lua, sv_datahandler, sv_logger.lua, sv_messagehandler.lua, sv_networking.lua, sv_updater.lua| Modules |
| ipgb\db | sv_cdb.lua, sv_mysql.lua, sv_sqlite.lua | SQL Modules |

>Files (relative to [IPGB-folder]/lua)

| File | Path | Function|
| :-------------: |:-------------:|:-----:|
| sv_ipgb_init.lua | autorun/server | IPGB-Core |
| cl_ipgb_init.lua | autorun/client | IPGB-Cl-Core (VGUI) |
| sv_config.lua | ipgb | Config |
| sv_datahandler.lua | ipgb | Manages (Write/Read/Find) generated files (logs, etc.)  |
| sv_logger.lua | ipgb | Mangages (Creates&Updates) Logs |
| sv_messagehandler.lua | ipgb | Formats Messages for easier use |
| sv_networking.lua | ipgb | Manages Networking (Send/Receive Informations) |
| sv_updater.lua | ipgb | Checks for Script Updates |
| sv_mysql.lua | ipgb\db | MySQL DB-Handler |
| sv_cdb.lua | ipgb\db|  | CDB DB-Handler |
| sv_sqlite.lua | ipgb\db| SQLite DB-Handler |



***

## Functions

Function Scheme:

`IPGB.[Category].[Function]`

_Example_: `IPGB.Util.updateCheck()`

> [Category] Types

| Type      | Description | Example |
| :-------------: |:-------------:|:-----:|
| Core | Important Core functions | IPGB.Core.CheckIP() |
| Util | Not-so-important (yet useful) functions | IPGB.Util.updateCheck() |
| Net | Networking functions | IPGB.Net.SendTesttoSV() (non-existent)|
| UI | Clientside VGUI Functions | IPGB.Net.ShowAdminMenu() (non-existent) |

> [Function] Types

Wont list up all the functions, sorry (Just too many)-

***

## Networking

Network Scheme:

`IPGB.[NetTask].[Adress].[TaskName]`

_Example_: `IPGB.NetReq.ToSV.WhitelistUpdate`

> [NetTask] Types

| Type      | Description | Example |
| :-------------: |:-------------:|:-----:|
| NetSend | Sends a specific information | Send SteamID from Client to Server |
| NetReq | Sends a Request | Requests a whitelist update |

> [AdressType] Types

| Type      | Description | Example |
| :-------------: |:-------------:|:-----:|
| ToSV | Sends a NetMessage to the Server | SteamID from Client to Server |
| ToCL | Sends a NetMessage to the Client | Whitelist entries from Server to client |

> [TaskName] Types

Won't list up all the network names here (Due to security reasons)
***

