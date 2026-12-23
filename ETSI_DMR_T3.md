
Setting Up DMR Trunking (Tier III) in RadioFoundry

This guide covers programming ETSI DMR Tier III and Motorola Capacity Max trunked systems in the RadioFoundry Codeplug Editor, plus how to monitor older Motorola Connect Plus (Conn+) systems.

Which DMR Trunking Protocol Does Your System Use?


Protocol	Supported by RadioFoundry Trunking?	How to Monitor It
ETSI DMR Tier III
	Yes (Native Tier III)	Program as a DMR Tier III trunked system
Motorola Capacity Max (CapMax)
	Yes (Tier III + Accept Invalid CRC)	Program as DMR Tier III; enable Accept Invalid CRC if the site alters control-channel checksums
Motorola Connect Plus (Conn+)
	No (Proprietary control protocol)	Program the site's frequencies as Conventional DMR channels in a scan list with Digital Monitor (DMon) enabled


Part 1: Setting Up a DMR Tier III


Step 1: Gather Your Site Details

Look up the site on RadioReference and collect:
1. Control Channel Frequencies (MHz): The active control channel (TSCC) and alternate control channels for your site. Current firmware hunts all programmed control channels in batches of 4 (past the old 8-channel limit).
2. Color Code (0–15): The repeater Color Code for the control channel.
3. Talkgroup IDs (Decimal): The decimal Talkgroup IDs you want to follow.
4. Channel Plan / LSNs (If Required): Standard ETSI Tier III systems broadcast voice channel assignments over the air (or use a standard frequency plan).
