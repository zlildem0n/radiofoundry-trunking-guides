
Step 1: Gather Your Site Information

Look up your local tower/site on RadioReference and note the following details:
1. Control Channel Frequency (MHz): The primary control channel (marked with "c") and any alternate control channels (marked with "a") for your specific tower.
2. NAC (Network Access Code, Hex): The 3-character hex NAC for that site (e.g., 293 or 1A0).
3. WACN & System ID (Hex): Optional, though entering them ensures your radio locks strictly onto your target system if another network uses the same frequency.
4. Talkgroup IDs (Decimal — Optional if Using "Follow All"): The decimal Talkgroup IDs (TGID) for the dispatch and operations channels you want to hear. If you don't want to manually enter talkgroups, you can skip creating Contacts/RX Group Lists and simply check Follow every group of the system on your P25 trunked channel to hear all unencrypted traffic on the site.
Note on Band Plans (IDEN): Most P25 Phase I and Phase II systems broadcast their frequency band plan automatically over the control channel. Leave the Band Plan table blank unless your system uses a non-standard custom band plan.

Step 2: Create the P25 System

1. Open the RadioFoundry Codeplug Editor and read your radio (or open your saved codeplug backup).
2. Navigate to the Systems (P25 Trunking) tab and click Add.
3. Configure the system fields:
	• Name: A short label for the site (e.g., County P25 or Local Tower).
	• NAC: Enter your site's 3-character hex NAC (or F7E if unknown).
	• WACN / System ID: Enter the hex values from RadioReference, or leave default if unknown.
	• Registration / TX Mode (Important): Set to Never (listen only) if you are not authorized on the system. This keeps the radio 100% passive so it never transmits an affiliation request.
4. Add your Control Channels:
	• Enter the primary control channel ("c") first, followed by any alternate control channels ("a") for that site.

Step 3: Add Talkgroups (Contacts) & an RX Group List (Optional if Using "Follow All")

1. Navigate to the Contacts tab and create an entry for each talkgroup you want to monitor:
	• Name: Display label for the talkgroup (e.g., Fire Dispatch, EMS Ops).
	• Call Type: Must be set to Group Call (Private Call entries will not match standard group voice grants).
	• ID: Enter the decimal Talkgroup ID.
2. (Recommended for Monitoring Multiple Agencies on One Channel) Navigate to the RX Group Lists tab:
	• Click Add, name the list (e.g., Fire & EMS), and add up to 32 Group Call contacts to the list.

Step 4: Create the P25 Trunked Channel & Assign a Zone

1. Navigate to the Channels tab and click Add.
2. Set up the channel:
	• Name: Channel name shown on your radio's Home screen.
	• Mode: Select P25 Trunked (P25T).
	• System: Choose the P25 system you created in Step 2.
	• RX Only: Check RX Only (TX Inhibit) for receive-only monitoring.
	• Choose Which Talkgroups to Follow:
		• Single Talkgroup: Select it in Contact and leave RX Group List blank.
		• Multiple Specific Talkgroups (Recommended): Assign your RX Group List (the radio follows both the channel's Contact and all talkgroups in the RX Group List) and leave Follow every group of the system unchecked.
		• All Site Activity (Follow All / Discovery Mode): Check Follow every group of the system to hear every unencrypted talkgroup active on that tower without needing any Contacts or RX Group Lists.
3. Navigate to the Zones tab and add your new P25 Trunked channel to a zone.
4. Click Write to Radio (and save a local backup of your codeplug).

Quick Troubleshooting

• Radio Stays on "Searching": Tune the control channel frequency in VFO mode (P25 Conventional) to confirm you can actually receive the tower from your location, and double-check that your NAC matches (or test with F7E).
• Garbled or Choppy Audio on a Simulcast Site: Multi-tower county simulcast cells (especially Phase II TDMA) can overload handheld receivers. Using a shorter antenna or an inline 10 dB to 15 dB SMA attenuator often cleans up simulcast distortion dramatically.
• Silence When a Talkgroup Lights Up: Encrypted P25 calls are automatically muted by the firmware.
