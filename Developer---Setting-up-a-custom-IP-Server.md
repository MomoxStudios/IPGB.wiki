> Note: There's no real reason to do this, IPGB comes with 2 reliable, free and unlimited IP-Servers. Only do this if you want to extend the script and if you know what you do!

***

`Custom URL`

The Custom URL must be the URL to your API. The format **MUST be** **JSON**. IPGB automatically adds the clientIP add the end, so **don't forget to add "/" at the end of your URL**.

Here's an example from **[freegeoip.net](http://freegeoip.net)** 

`http://freegeoip.net/json/` would be the valid config entry

***

`CC key`

(Had no better name for it). Your API returns a JSON table and as you might know, one part of this table is the countryCode, but because there is no global default name for this, you might have to enter the name of the value.

Here's an example from **[freegeoip.net](http://freegeoip.net)** 

![Image](https://momoxstudios.net/wp-content/uploads/2017/03/7200e08b8c1.png)

Have a look at line 6 ( "country_code": "US",). freegeoip.net uses "country_code", whereas others use "countryCode" or "CC". Note: **This is case-sensitive ** .

So just enter whatever returns the two-digit Country code in the "CC key" field.


Still stuck? [Create a ticket](https://scriptfodder.com/dashboard/support/tickets/create/3384), I'll surely help you :)