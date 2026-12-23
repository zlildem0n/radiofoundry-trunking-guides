Setting Up a Multi-Site P25 Trunked System in RadioFoundry

This guide covers programming a multi-site / regional P25 Phase I or Phase II trunked system (such as a statewide network or multi-county system) in the RadioFoundry Codeplug Editor.

Step 1: Plan Your Multi-Site Strategy

Before entering frequencies, decide how you want to organize your towers:
• Combined Regional System (Best for Everyday Listening): Put the primary control channels for all towers in your coverage area into one P25 system, assign a curated RX Group List (up to 32 talkgroups), and keep Follow every group of the system turned OFF. This lets you monitor specific agencies across multiple counties without unrelated regional traffic interrupting.
• Individual Single-Site Systems (Best for Talkgroup Discovery): If you want to discover new or unlisted talkgroups on a specific tower, create a separate single-site system for that tower with Follow every group of the system turned ON.

Step 2: Gather & Order Your Tower Control Channels

Look up the sites in your area on RadioReference and collect:
1. Primary Control Channels Only ("c"): Multi-site P25 systems rarely rotate off their primary control channel. Programming only each site's primary "c" frequency (rather than every alternate "a" frequency) keeps your hunt list short so your radio locks onto a site much faster.
2. Order Closest to Farthest (Most Important): Place your nearest, strongest line-of-sight towers at the top of the control-channel list and distant fringe towers at the bottom.
	• Note: Current RadioFoundry firmware searches all programmed control channels (beyond the old 16-channel cap), paging through them in groups of 16 until it acquires an active site.
3. NAC (Network Access Code, Hex):
	• If all towers share the same NAC: Enter that 3-character hex NAC.
	• If towers use different NACs (Current Firmware): Set the system NAC to F7E (wildcard / any NAC) so the radio does not skip towers with different NACs.
	• Per-Site NACs (Upcoming PR #1791): Once per-site NAC support merges, each site entry in the system stores its own 3-character hex NAC (and all control channels linked to that site automatically share it).
4. WACN & System ID (Hex): Strongly recommended on multi-site systems—entering the network's WACN and System ID ensures that using F7E (wildcard NAC) will never accidentally lock onto a different agency's P25 system sharing a frequency.

Step 3: Create the Multi-Site P25 System

1. Open the RadioFoundry Codeplug Editor and read your radio (or load your saved codeplug backup).
2. Go to the Systems (P25 Trunking) tab and click Add.
3. Configure the system:
	• Name: A clear regional name (e.g., State P25 North or 6-County P25).
	• NAC: Enter F7E (if towers use mixed NACs) or the shared 3-character hex NAC.
	• WACN & System ID: Enter the hex values for your network from RadioReference.
	• Registration / TX Mode (Important): Set to Never (listen only) for passive monitoring so the radio never transmits an affiliation or registration request.
4. Add your Control Channels:
	• Enter each site's primary control channel ("c") ordered closest to farthest from your location (use the editor's Move Up / Move Down / Move To buttons to organize them).

Step 4: Add Talkgroups (Contacts) & an RX Group List

1. Go to the Contacts tab and add the talkgroups you want to monitor across the region:
	• Name: Clear agency/channel label (e.g., State Police Dispatch, Regional Fire).
	• Call Type: Must be set to Group Call (Private Call entries will not match standard group voice grants).
	• ID: Enter the decimal Talkgroup ID.
2. Go to the RX Group Lists tab and click Add:
	• Name the list (e.g., Regional Ops) and add up to 32 Group Call contacts.
	• Tip: Keep regional RX Group Lists focused on talkgroups actually carried on your local towers—wide-area systems typically only broadcast a talkgroup on towers where a subscriber radio is affiliated.

Step 5: Create the P25 Trunked Channel & Assign a Zone

1. Go to the Channels tab and click Add.
2. Configure the channel:
	• Name: Display name shown on the Home screen.
	• Mode: Select P25 Trunked (P25T).
	• System: Select your multi-site P25 system from Step 3.
	• RX Only: Check RX Only (TX Inhibit).
	• Contact & RX Group List:
		• Assign your RX Group List (the radio follows both the channel's Contact and every talkgroup in the RX Group List).
		• Leave Follow every group of the system unchecked (unless using a dedicated discovery channel).
3. Go to the Zones tab and add the channel to your desired zone.
4. Click Write to Radio (and save a backup copy of your codeplug).

Multi-Site Tips & Troubleshooting

• Radio Locks Onto a Weak Distant Tower First: Move your closest high-elevation tower's control channel to position #1 in the system's control-channel list (or use Site Lock / Roam Now once PR #1902 merges).
• Missing Calls on One Specific Tower: Double-check that the tower's NAC isn't filtered out (test with F7E + valid WACN/System ID) and verify that the talkgroup you want is actually carried on that local site.
• Simulcast Multipath Distortion: If a multi-tower simulcast cell sounds choppy despite full signal bars, try a shorter antenna or an inline 10 dB to 15 dB SMA attenuator to prevent front-end overload and distant-tower multipath interference.
