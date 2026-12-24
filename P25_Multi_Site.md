
Setting Up a Multi-Site P25 Trunked System in RadioFoundry

This guide covers programming a multi-site / regional P25 Phase I or Phase II trunked system (such as a statewide network or multi-county system) in the RadioFoundry Codeplug Editor.

Step 1: Plan Your Multi-Site Strategy

Before entering frequencies, decide how you want to organize your towers:
• Combined Regional System (Best for Everyday Listening): Put the primary control channels for all towers in your coverage area into one P25 system, assign a curated RX Group List (up to 32 talkgroups), and keep Follow every group of the system turned OFF. This lets you monitor specific agencies across multiple counties without unrelated regional traffic interrupting.
• Individual Single-Site Systems (Best for Talkgroup Discovery / Follow All): If you don't want to manually enter talkgroups—or want to discover new or unlisted talkgroups on a specific tower—create a separate single-site system for that tower with Follow every group of the system turned ON.

Step 2: Gather and Order Tower Control Channels

Find your nearby sites on RadioReference and pull these details:
1. Primary Control Channels ("c") Only: Regional networks rarely move off their main control frequency. Skipping alternate ("a") frequencies keeps your scan list short for quicker lock-on.
2. Sort Closest to Farthest: Put nearby line-of-sight towers first and distant sites last.
	• Note: Recent firmware scans past the old 16-channel limit in 16-channel pages until a site locks.
3. Network Access Code (NAC, Hex):
	• Shared NAC: Enter that 3-digit hex code if every site uses the same one.
	• Mixed NACs (Current Builds): Use F7E (wildcard) so the radio does not ignore neighboring sites.
	• Per-Site NACs (PR #1791): Once merged, each site stores its own 3-digit hex NAC, shared across its control channels.
4. WACN and System ID (Hex): Always enter both when using F7E so your radio never locks onto a different system sharing a frequency.
5. Talkgroup IDs (Decimal — Optional if Using "Follow All"): Collect the decimal Talkgroup IDs (TGID) for the agencies you want to monitor. If you don't want to manually enter talkgroups, you can skip creating Contacts/RX Group Lists and check Follow every group of the system on your P25 trunked channel to hear all unencrypted traffic carried on the active tower.
Note on Band Plans (IDEN): Most P25 Phase I and Phase II systems broadcast their frequency band plan automatically over the control channel. Leave the Band Plan table blank unless your system uses a non-standard custom band plan.

Step 3: Build the Regional System

1. Open the RadioFoundry Codeplug Editor and read your radio or load a backup.
2. Open the Systems (P25 Trunking) tab and select Add.
3. Enter your system settings:
	• Name: Use a clear regional label (such as State P25 North).
	• NAC: Enter F7E for mixed sites or your shared 3-digit hex NAC.
	• WACN & System ID: Enter the hex IDs from RadioReference.
	• Registration / TX Mode: Choose Never (listen only) to keep the radio completely passive.
4. Enter your Control Channels:
	• Add each site's primary ("c") control frequency ordered closest to farthest using Move Up, Move Down, or Move To.

Step 4: Set Up Talkgroups and an RX Group List (Optional if Using "Follow All")

1. Open the Contacts tab and add your target talkgroups:
	• Name: Give each talkgroup a clear agency label.
	• Call Type: Select Group Call (Private Call entries ignore standard group grants).
	• ID: Type the decimal Talkgroup ID.
2. Open the RX Group Lists tab and select Add:
	• Name the list and add up to 32 Group Call contacts.
	• Tip: Only include talkgroups carried on your local towers, since wide-area systems only route audio to sites with an active subscriber radio.

Step 5: Create the Trunked Channel and Assign a Zone

1. Open the Channels tab and select Add.
2. Fill in the channel options:
	• Name: Label shown on the radio's Home screen.
	• Mode: Pick P25 Trunked (P25T).
	• System: Choose the regional system you built in Step 3.
	• RX Only: Enable RX Only (TX Inhibit).
	• Choose Which Talkgroups to Follow:
		• Multiple Specific Talkgroups (Recommended): Select your RX Group List (the radio monitors both the channel Contact and every list member) and leave Follow every group of the system unchecked.
		• All Tower Activity (Follow All / Discovery Mode): Check Follow every group of the system to hear every unencrypted talkgroup carried on the active tower without needing any Contacts or RX Group Lists.
3. Open the Zones tab and place the channel into a zone.
4. Select Write to Radio and save a backup copy of your codeplug.

Quick Troubleshooting

• Locking Onto a Weak Tower: Move your strongest local control channel to slot #1 (or use Site Lock / Roam Now after PR #1902 merges).
• Silent Local Site: Confirm your NAC is not blocking the tower (test with F7E plus valid WACN/System ID) and verify that the talkgroup is active on that tower.
• Choppy Simulcast Audio: Try a shorter antenna or an inline 10 dB to 15 dB SMA attenuator to cut front-end overload and distant multipath interference.
