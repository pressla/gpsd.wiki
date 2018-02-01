The problem of a rotating mast with masttop wind measurement is the mast angle has to be corrected by the misalignment to the boat heading. This angle changes within seconds of tactical sailtrim and requires a fast but robust solution.

The idea is to measure the heading of the mast in addition to the boat heading, either by a seperate NMEA0183 fluxgate mounted to the mast or by a more elegant way, use a windmeter with integrated heading signal such as the Calypso Anemometer https://calypsoinstruments.com.

The reason to use NMEA0183 serial signal is to keep the wrong wind signal away from the NMEA 2000 Bus, where all instruments, pilot, etc is connected to. In fact the real masttop heading is interesting only for diagnosis or tactical repeatability.

Typically one would always need the corrected AWA on the N2k network.

The vYacht https://www.vyacht.net box with the open source GPSD allowed to manipulate the incoming 0183 protocol commands as well the N2k Heading signal, calculate the difference, correct the AWA and "generate" a new 0183 $MWV message with correct AWA.

GPSD will distribute the new signal to TCPIP,wifi and also to the N2k Bus, where all other calulations such as TWS or laylines are based on the correct AWA now.

![](https://github.com/pressla/gpsd/blob/master/Screenshot%20from%202018-01-31%2020-45-32.png?raw=true)

![](https://github.com/pressla/gpsd/blob/master/Screenshot%20from%202018-01-31%2021-02-34.png?raw=true)