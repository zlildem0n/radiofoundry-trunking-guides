
Setting Up Motorola Capacity Max in RadioFoundry

Motorola Capacity Max (CapMax) is Motorola's enterprise DMR Tier III trunking platform. Because it is built on the ETSI DMR Tier III standard, RadioFoundry can natively trunk-track Capacity Max sites—often requiring one extra checkbox (Accept Invalid CRC) when a system modifies its control-channel checksums.

Step 1: Gather Your Site Information

Look up your local Capacity Max site on RadioReference and collect:
1. Control Channel Frequencies (MHz): The active Time-Slot Control Channel (TSCC) and any alternate control channels for your site. Current RadioFoundry firmware hunts all programmed control channels in batches of 4 (past the old 8-channel limit).
2. Color Code (0–15): The repeater Color Code for the control channel.
3. Talkgroup IDs (Decimal): The decimal Talkgroup IDs (TGID) you want to monitor.

Step 2: Create the DMR Tier III System

1. Open the RadioFoundry Codeplug Editor and read your radio or load your saved backup.
2. Go to the Systems tab, select DMR Tier III, and click Add.
3. Configure the system:
	• Name: Give the system a clear label.
	• Color Code: Enter the site's Color Code (0–15).
	• Control Channels: Enter the primary control channel first, followed by any alternate control channels (ordered closest to farthest).
	• Registration / TX Mode: Set to Never (listen only) for passive scanning (recent firmware allows listen-only Tier III reception even with a blank DMR Radio ID).

Step 3: Add Talkgroups and an RX Group List

1. Go to Contacts and add each target talkgroup as a Group Call with its decimal ID.
2. Go to RX Group Lists, click Add, name the list, and add up to 32 Group Call contacts.
