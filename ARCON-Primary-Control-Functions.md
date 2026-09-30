## For the first release of ARCON
The primary control functions available via the TCP control socket are:

1) `ptton` -- PTT ON
2) `pttoff` -- PTT OFF
3) `pttdata` -- DATA port ptt (optional based on radio type)
4) `spliton` -- Split VFO ON
5) `splitoff` -- Split VFO OFF
6) `tovfob` -- Move to VFO A
7) `tovfob` -- Move to VFO B
8) The `mode [modename]` command allows for radio mode changing.  The suggested base set of modes are USB,LSB,AM,CW,DATA1,DATA2,DATA3.  The user may add custom mode names at will in the RSON file (by manual edit) to enable custom or esoteric modes.  For instance, a user may wish to add modes LDATA1,LDATA2,LDATA3 to have LSB based DIGITAL modes available.
9) The `vfoafreq [freq in Hz]` and `vfobfreq [freq in Hz]` commands allow frequency setting by VFO (if applicable on the hardware, else use vfoafreq only).
10) The `debug on|off` command allows the user/tester to send raw radio commands (as string) to see the result.  When debug is off, no raw user entered commands are sent to the radio.
11) The `radiofile [radio file path]` command allows the user to load a new radio file.  Once this is done, the user must restart (12) below) in order to create the new radio connection and use it.
12) The `restart` command will restart the radio device connection using the currently loaded radio file (11. and 12. together allow the user to switch radios entirely, on the fly).
13) The `help` command shows a list of valid commands.

Not all radios will accommodate all of the control functions.  Any functions which are not implemented are simply left blank when building the RSON file for the radio.  This avoids trying to send the command to the radio at all.
