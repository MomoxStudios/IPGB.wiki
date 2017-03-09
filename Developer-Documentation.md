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

