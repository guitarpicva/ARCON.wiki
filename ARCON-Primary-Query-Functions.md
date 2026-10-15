ARCON includes a few query functions in order to let the client program find a few key values about a running system.

1. ?mode -- queries the Radio Device for it's current operating mode as listed in the RSON file's "mode":{[]} section.  Returns the mode name as found in the RSON file.  Since the user may create their own mode names, this CAN be user specific.  See the list of standard modes in the RSON UI program.
2. ?vfoa -- queries the Radio Device for the frequency of the VFO A (or equivalent) and returns "vfoa xxxxxxxx" where "xxxxxxxx" is the frequency in Hz with a minimum of 6 numerals.
3. ?vfob -- same as ?vfoa but for the VFO B (or equivalent). NOTE: not all radios have the notion of two vfos that are addressable.
4. ?vfo -- queries the Radio Device for the currently active vfo (a or b).  If the radio device has no specific way to track a vs. b, then ARCON will keep track of the last known vfo in use.

Other queries are likely to be added in the future, but these allow for a working system now.