
Setting Up a P25 Simulcast System in RadioFoundry

A P25 Simulcast system uses multiple tower sites transmitting the exact same control and voice frequencies at the exact same time to cover a county or metro area as one seamless cell. Even though multiple physical towers are broadcasting, you program a simulcast cell in the RadioFoundry Codeplug Editor as a single-site P25 system, then optimize your RF signal to prevent multipath overlap.

Step 1: Gather Your Simulcast Cell Information

Look up your local simulcast cell on RadioReference and collect:
1. Supported Frequency Band Check (VHF / UHF Only): Verify that the simulcast cell operates on VHF (136–174 MHz) or UHF (400–520 MHz). Most handhelds running RadioFoundry (such as the Baofeng DM-32UV) do not have 700/800 MHz receiver hardware.
2. Control Channel Frequencies (MHz): Grab the primary control channel (marked with "c") and any alternate control channels (marked with "a") listed for that simulcast cell.
3. NAC (Network Access Code, Hex): Note the 3-character hex NAC for that simulcast cell (if your county splits into North and South simulcast cells, each cell typically has its own NAC and separate frequency list).
4. WACN & System ID (Hex): Optional, though recommended to ensure the radio locks strictly onto your target network.
5. Talkgroup IDs (Decimal — Optional if Using "Follow All"): Collect the decimal Talkgroup IDs (TGID) for the unencrypted agencies you want to hear (many simulcast systems encrypt Law Enforcement while leaving Fire/EMS in the clear). If you don't want to manually enter talkgroups, you can skip creating Contacts/RX Group Lists and simply check Follow every group of the system on your P25 trunked channel to hear all unencrypted traffic on the cell.
Note on Band Plans (IDEN): Most P25 Phase I and Phase II systems broadcast their frequency band plan automatically over the control channel. Leave the Band Plan table blank unless your system uses a non-standard custom band plan.

Step 2: Create the P25 System

1. Open the RadioFoundry Codeplug Editor and read your radio (or load your saved codeplug backup).
2. Go to the Systems (P25 Trunking) tab and click Add.
3. Configure the system fields:
	• Name: Give the simulcast cell a clear label (e.g., County North P25).
	• NAC: Enter the simulcast cell's 3-character hex NAC (or F7E if unknown).
	• WACN / System ID: Enter the hex values from RadioReference, or leave default if unknown.
	• Registration / TX Mode (Important): Set to Never (listen only) so the radio stays 100% passive and never transmits an affiliation request.
4. Add your Control Channels:
	• Enter the primary control channel ("c") first, followed by any alternate control channels ("a") for that simulcast cell.

Step 3: Add Talkgroups (Contacts) & an RX Group List (Optional if Using "Follow All")

1. Go to the Contacts tab and add each unencrypted talkgroup you want to monitor:
	• Name: Display label (e.g., County Fire Dispatch, EMS Ops).
	• Call Type: Must be set to Group Call (Private Call entries will not match standard group voice grants).
	• ID: Enter the decimal Talkgroup ID.
2. (Recommended for Monitoring Multiple Agencies on One Channel) Go to the RX Group Lists tab:
	• Click Add, name the list (e.g., County Fire/EMS), and add up to 32 Group Call contacts.

Step 4: Create the P25 Trunked Channel & Assign a Zone

1. Go to the Channels tab and click Add.
2. Configure the channel:
	• Name: Channel name shown on your radio's Home screen.
	• Mode: Select P25 Trunked (P25T).
	• System: Select the P25 system you created in Step 2.
	• RX Only: Check RX Only (TX Inhibit).
	• Choose Which Talkgroups to Follow:
		• Single Talkgroup: Select it in Contact and leave RX Group List blank.
		• Multiple Specific Talkgroups (Recommended): Assign your RX Group List (the radio follows both the channel's Contact and all talkgroups in the RX Group List) and leave Follow every group of the system unchecked.
		• All Cell Activity (Follow All / Discovery Mode): Check Follow every group of the system to hear every unencrypted talkgroup active on the simulcast cell without needing any Contacts or RX Group Lists.
3. Go to the Zones tab and add your new P25 Trunked channel to a zone.
4. Click Write to Radio (and save a local backup copy of your codeplug).

Step 5: Optimize Simulcast Reception on Your Handheld

If your radio shows full signal bars yet audio is choppy, robotic, or drops voice grants:
• Use a Stubby Antenna or 10–15 dB SMA Attenuator: High-gain antennas pull in more distant overlapping towers and overload direct-conversion handheld receivers (such as the DM-32UV).
• Reposition Slightly: Moving the radio 6–18 inches on a desk or shelf often places the antenna in a natural null for a secondary interfering tower.
• See Also: Check P25 Simulcast Troubleshooting for deeper RF and antenna fixes.
