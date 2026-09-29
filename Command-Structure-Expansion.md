## Planned expansion of command structures
The DStar radios which have a Fast Data function will be adding multiple commands to the future ARCON functionality.  That particular data set will be encapsulated in a `"dstar":{}` JSON object.  DStar or other VHF/UHF activities will require multiple parameters, such as split, tone, tsql, digital squelch, and in the case of DStar, own and other and relay call signs in use.  DStar will be the primary focus since for data, DStar is the most readily usable system (Fast Data) available today.

User created functions which can direct the radio device shall be added via a "user_commands":{} object.  In this way future radios may be accommodated as well as allowing the programs which use ARCON to be modeled and impelemented quickly.

Channelized operation is a future enhancement as well, which simplifies many commercial radios like CODAN, which can then be addressed by the channel text name where the channel is set up in the radio programming already.  Proposed command structure would be 

`chan 'Channel Name Here'```

The channelized data structure could look like:
```
{ "channels": [
    {"1": "Channel Name One"},
    {"2":"Channel Name Two"},
    {"3":"Channel Name Three"}
  ]
}
```
Adding the channels data structure allows use of the channel list in a UI.  The key allows for natural order sorting at the user's discretion.

Obvious extensions to ARCON would be things like serially or TCP connected modems, switches, etc.  Each PHYSICAL connection must be met with an ARCON instance, unless and until ARCON is extended to encompass "on-the-fly" connectivity to devices based on the JSON model which has been read.