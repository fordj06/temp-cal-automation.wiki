The ISOTECH microK is a precision thermometry bridge that can achieve sub mK precision. To expand the amount of test channels a ISOTECH microsKanner multiplexer is used. The microsKanner connects to the microK via rs232 ports on the back of the instruments. To communicate with the instrument only one connection to the test computer is required. The measurement system is controlled using SCPI commands. The full command set can be found in the ISOTECH microK [user manual](http://www.isotechna.com/v/vspfiles/product_manuals/Isotech/microK%20250-500%20User%20Manual.pdf).

There is no direct interface between measurements made using the front panel interface and measurements requested using the serial interface. Measurements take some time to complete so there is a delay in response to serial measurement requests if measurements are being made via the front panel. For this reason only the reference channel is selected via the front panel. If 


### ISOTECH microK Serial Port Parameters 
**Baud rate:** 9600

**Data bits:** 8 

**Stop bits:** 1 

**Parity:** None

**Flow control:** None


### Relevant Commands 

To read the reference value: `READ<ch>`. Example, `READ2`