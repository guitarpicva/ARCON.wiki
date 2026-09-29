## For the first release of ARCON
The primary control functions available via the TCP control socket are:

1) PTT ON
2) PTT OFF
3) PTT DATA (optional based on radio type)
4) Split VFO ON
5) Split VFO OFF
6) Move to VFO A
7) Move to VFO B
8) Mode change -- the suggested base set of modes are USB,LSB,AM,CW,DATA1,DATA2,DATA3.  The user may add custom mode names at will in the RSON file to enable custom or esoteric modes.  For instance, a user may wish to add modes LDATA1,LDATA2,LDATA3 to have LSB based DIGITAL mode switching.
9) Frequency setting by VFO (if applicable on the hardware).
10) Debug on or off.  This allows the tester to send raw radio commands to see the result.  When debug is off, no raw user entered commands are sent to the radio.

Not all radios will accommodate all of the control functions.  Any functions which are not implemented are simply left blank when building the RSON file for the radio.  This avoids trying to send the command to the radio at all.
