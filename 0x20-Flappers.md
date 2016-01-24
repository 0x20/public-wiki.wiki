# What?

Splitflaps attached to a raspberry pi.

# How?

Every time someone calls gatekeeper, flapper shows first four characters of name. Sets text to 0x20 after few seconds. The sensor to detect what the current position is is broken. The flappers go to 0x20 after x seconds and expect the text to be 0x20 at boot.

You can control the flaps manually by net-catting a string. `@@@@` is 0x20.

    echo '@@@@' | netcat flappers.0x20.be 1337

**Pleas put them back to 0x20 after use, otherwise the flapper has no way of knowing what state it is in after power-off...**