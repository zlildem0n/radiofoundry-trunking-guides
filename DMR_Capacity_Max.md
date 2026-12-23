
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


Step 4: Create the Channel, Enable Accept Invalid CRC, and Assign a Zone

1. Open the Channels tab and select Add.
2. Set Mode to DMR Tier III, link your Capacity Max system, and check RX Only.
3. Pick your RX Group List (or check Follow every group of the system to monitor all unencrypted calls).
4. Turn on Accept Invalid CRC if the radio stays on "Searching". Capacity Max sites commonly alter checksums on control and voice link frames, and this setting lets RadioFoundry decode them while forcing receive-only operation.
5. Place the channel into a Zone and select Write to Radio (plus save a local codeplug backup).


Channel Plan & LSNs (When Entering Just the Control Channel Isn't Enough)

• When Entering Only the Control Channel (CC) Works: • If the system broadcasts explicit frequencies in its grant messages (or uses a standard band plan), RadioFoundry automatically tunes voice calls using only the control channel frequency. • When You Must Enter the Channel Plan (LSN + RX Frequency): • Many DMR Tier III systems only broadcast Logical Channel Numbers (LCN) or Logical Slot Numbers (LSN) over the control channel without sending the actual MHz frequency. • If your radio locks onto the control channel (shows active talkgroup grants) but never tunes to voice audio, open the system's Channel Plan table in the Codeplug Editor and enter each repeater's LSN and RX Frequency. • How to Convert RadioReference LCN to RadioFoundry LSN: • RadioReference usually lists repeater LCNs (1, 2, 3...), whereas DMR Tier III systems assign grants by LSN (Logical Slot Number): • Slot 1 LSN = (LCN × 2) - 1 • Slot 2 LSN = LCN × 2 • Quick Example: If LCN 1 is 461.6125 MHz, enter LSN 1 = 461.6125 MHz (Slot 1) and LSN 2 = 461.6125 MHz (Slot 2). If LCN 2 is 462.1125 MHz, enter LSN 3 = 462.1125 MHz and LSN 4 = 462.1125 MHz.
