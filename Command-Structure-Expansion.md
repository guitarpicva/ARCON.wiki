## Planned expansion of command structures

### DStar and VHF/UHF Operation
The DStar radios which have a Fast Data function will be adding multiple commands to the future ARCON functionality.  That particular data set will be encapsulated in a `"dstar":{}` JSON object.  DStar or other VHF/UHF activities will require multiple parameters, such as split, tone, tsql, digital squelch, and in the case of DStar, own and other and relay call signs in use.  DStar will be the primary focus since for data, DStar is the most readily usable system (Fast Data) available today.

### User Commands (currently underway 2026-10).
User created commands which can direct the radio device shall be added via a "user_commands" object.  The key name is at the user's discretion, but coordination with software providers would be prudent in order to normalize commonly seen user commands.  As the need and use of some commands becomes pervasive they would be added to the "official" community maintained RSON files as "standard" commands.

An example for the Yaesu FT-450D which can turn the SPOT function on and off and create 3 AF Gain presets:
```
"userCommands": [
  {"spoton":"CS1"},
  {"spotoff":"CS0"},
  {"voll": "AG0010"},
  {"volm": "AG0020"},
  {"volh": "AG0030"},
  {"mute": "AG0000"}
]
```
User commands may not re-use existing ARCON key names. If no "user_commands" are created the key should still be in the RSON file with an empty array as it's value `"user_commands": []`

In this way future radios may be accommodated as well as allowing the programs which use ARCON to be modeled and implemented quickly. A special `user` command prefix *may* be employed in order to find the `user_commands` area in the RSON file.  This avoids traversing the entire JSON file to find the command label, as well as allowing the ability to re-use the same label in edge cases.  Inside ARCON the user_commands list will be stored as a SplayTreeMap, which is accessed in sorted order to allow for use with UI's.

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
Obvious extensions to ARCON could be things like serially or TCP connected modems, antenna switches, etc.