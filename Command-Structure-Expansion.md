## Planned expansion of command structures

### DStar and VHF/UHF Operation
The DStar radios which have a Fast Data function will be adding multiple commands to the future ARCON functionality.  That particular data set will be encapsulated in a `"dstar":{}` JSON object.  DStar or other VHF/UHF activities will require multiple parameters, such as split, tone, tsql, digital squelch, and in the case of DStar, own and other and relay call signs in use.  DStar will be the primary focus since for data, DStar is the most readily usable system (Fast Data) available today.

### User Commands (currently underway 2026-10).
User created commands which can direct the radio device shall be added via a "user_commands":{} object.  In this way future radios may be accommodated as well as allowing the programs which use ARCON to be modeled and implemented quickly. A special `user` command prefix may be employed in order to find the `user_commands` area in the RSON file.  This avoids traversing the entire JSON file to find the command label, as well as allowing the ability to re-use the same label in edge cases.

### Channelized Operation
Channelized operation is a future enhancement as well, which simplifies many commercial radios like CODAN, which can then be addressed by the channel text name where the channel is set up in the radio programming already.  Proposed command structure would be 

`chan 'Channel Name Here'```

The channelized data structure inside an RSON file could look like:
```
"channels": [
    {"1": "Channel Name One"},
    {"2":"Channel Name Two"},
    {"3":"Channel Name Three"}
  ]
```
Adding the channels data structure allows use of an ordered channel list in a UI.  The key allows for natural order sorting at the user's discretion.

### Other Extensions
Obvious extensions to ARCON could be things like serially or TCP connected modems, antenna switches, etc.  Each PHYSICAL connection must be met with a running ARCON instance of its own.