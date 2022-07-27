# Wifi Printer Driver
wifiprn.drv is an installable driver that enables printing directly to your network printer from your ZX Spectrum Next.

The latest release can be found at the following URL

Releases: [https://github.com/taylorza/zxn-wifiprn/releases](https://github.com/taylorza/zxn-wifiprn/releases?fbclid=IwAR3OhYTcQFM2l3iBWZ5F0_z-xLGUrRoSNfK0ecXd7QkmkQJTcbYd9D2m88g)

# Installing the Driver
1. Make sure your ZX Spectrum Next has been joined to your wifi network. 
2. Copy the driver file onto your ZX Spectrum Next SD Card. 
3. Install the driver using the following command

`.install wifiprn.drv`

4. Tell the driver what your printer's IP address is.
For this we will open channel #3, which is the default printer channel, and configure the IP address used by the driver using the following command

`open #3,"d>P>[printer IP address]"`

Where `[printer IP address]` is replaced with the IP of your printer. In my case my printer is at IP address `192.168.5.39` so I would enter the following

`open #3, "d>P>192.168.5.39"`

5. Start printing! Since we opened the default channel 3, the standard BASIC `LPRINT` and `LLIST` commands should work as expected.

Try this

`LPRINT "Hello from your ZX Spectrum Next"`

If you used a channel other than 3 you can explicitly specify the channel to print to. For example, if you opened using channel 5 the following should work.

`PRINT #5, "Hello from your ZX Spectrum Next"`

Note, since we are explicitly specifying the channel we can just use the standard `PRINT` statement.

# Tested Printers
|Manufacturer|Model|Working|Not Working|Notes|
|------------|-----|-------|-----------|-----|
|EPSON|WF-3520|:white_check_mark:|||
