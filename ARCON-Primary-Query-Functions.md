ARCON includes a few query functions in order to let the client program find a few key values about a running system.

1. ?mode -- queries the Radio Device for it's current operating mode as listed in the RSON file's "mode":{[]} section.  Returns the mode name as found in the RSON file.  Since the user may create their own mode names, this CAN be user specific.  [See the list of standard modes]() expected to be valid in every RSON file.
2. ?vfoa -- queries the Radio Device for the frequency of the VFO A (or equivalent) and returns