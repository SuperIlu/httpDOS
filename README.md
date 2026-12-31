# HTTPS Webserver for MS-DOS
This is a minimal HTTPS capable webserver for MS-DOS.

- HTTP code was taken from https://github.com/starnight/MicroHttpServer
- TLS is provided by https://github.com/Mbed-TLS/mbedtls
- TCP/IP stack is https://www.watt-32.net/
- INI file reading is provided by https://github.com/rxi/ini

## Quick start
- Run some kind of DOS (MS-DOS, FreeDOS, ???)
- Extract the release ZIP file to e.g. `C:\HTTPDOS`
- Load a packet driver for your network card (Packet drivers can e.g. be found on packetdriversdos.net or on crynwr.com or www.georgpotthast.de)
- Change to `C:\HTTPDOS` and run `HTTPDOS.EXE`
- Watch the output for the IP-address (the default `WATTCP.CFG` uses DHCP)
- Connect to `https://<your ip address>/`
- Allow the browser to connect to a site with a self-signed certificate
- Be amazed :)

## Configuration
- See `HTTPDOS.INI` for an example server configuration.
- See `dosbox.conf` for an example configuration for DOSBox-staging

## Self signed certificate
You need to provide matching TLS/SSL certificates in order to run the server.
Self signed certificates can be generated using `genkeys.sh`.

`genkeys.sh`, `cert.conf` and `csr.conf` were created following https://devopscube.com/create-self-signed-certificates-openssl/

## NOISE.SYS
A random number generator can be obtained here: https://github.com/robrwo/noise.sys

## NE2000.COM
A NE2000 packet driver can be found on [this](http://www.georgpotthast.de/sioux/packet.htm) page [here](http://www.georgpotthast.de/sioux/pktdrv/ne2000.zip).

## License
Micro HTTP Server's code uses the BSD license, so httpDOS uses the same license. See LICENSE.md file.

# ChangeLog
## v0.0.5
- Adds rudimentary CGI function (implementation contributed by arjunae)
- Updates mbedTLS to 3.6.8
- added example `dosbox.conf` for [DOSBox-staging](https://www.dosbox-staging.org/)
