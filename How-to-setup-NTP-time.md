# What is NTP time?
If you don't know what NTP time is, I suggest you google it first.

# How to setup NTP time in XPClock
To setup NTP time, first go to the settings menu (by clicking `F2`) and set the time source drop down, by default set to `Local (System Time)`, to `Network (NTP)`, set your time zone and click save.

Most users won't need to edit anything else, however, if you have a custom NTP server or want to use another server like `time.windows.com`, or a custom server in general, you just need to set the address to either the host name or the IP address.

If you do edit the sync interval, it is strongly recommended to keep it at least above 30 seconds to prevent from constantly pinging a server.

![ntpexample](https://github.com/Totally-A-Boar/XPClock/blob/main/assets/NTP.gif)