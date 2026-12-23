
Setting Up ETSI DMR Tier III in RadioFoundry

This guide walks through programming a standard open-standard ETSI DMR Tier III trunked radio system in the RadioFoundry Codeplug Editor.

Step 1: Gather Your Site Information

Look up your local DMR Tier III site on RadioReference and collect:
1. Control Channel Frequencies (MHz): The active Time-Slot Control Channel (TSCC) and any alternate control channels for your site. Current RadioFoundry firmware hunts all programmed control channels in batches of 4 (past the old 8-channel limit).
2. Color Code (0–15): The repeater Color Code for the control channel.
3. Talkgroup IDs (Decimal): The decimal Talkgroup IDs (TGID) you want to monitor.
4. Channel Plan / LSNs (If Required): Check whether the system broadcasts explicit frequencies over the air or uses Logical Channel Numbers (LCN / LSN).

Step 2: Create the DMR Tier III System

1. Open the RadioFoundry Codeplug Editor and read your radio or load your saved codeplug backup.
2. Go to the Systems tab, select DMR Tier III, and click Add.
3. Configure the system:
	• Name: Give the system a clear label (e.g., Local Tier III).
	• Color Code: Enter the site's Color Code (0–15).
	• Control Channels: Enter the primary control channel first, followed by any alternate control channels (ordered closest to farthest).
	• Registration / TX Mode: Set to Never (listen only) for passive monitoring (recent firmware allows listen-only Tier III reception even with a blank DMR Radio ID).

Channel Plan & LSNs (When Entering Just the Control Channel Isn't Enough)

• When Entering Only the Control Channel (CC) Works:
	• If the system broadcasts explicit frequencies in its grant messages (or uses a standard band plan), RadioFoundry automatically tunes voice calls using only the control channel frequency.
• When You Must Enter the Channel Plan (LSN + RX Frequency):
	• Many DMR Tier III systems only broadcast Logical Channel Numbers (LCN) or Logical Slot Numbers (LSN) over the control channel without sending the actual MHz frequency.
	• If your radio locks onto the control channel (shows active talkgroup grants) but never tunes to voice audio, open the system's Channel Plan table in the Codeplug Editor and enter each repeater's LSN and RX Frequency.
• How to Convert RadioReference LCN to RadioFoundry LSN:
	• RadioReference usually lists repeater LCNs (1, 2, 3...), whereas DMR Tier III systems assign grants by LSN (Logical Slot Number):
		• Slot 1 LSN = (LCN × 2) - 1
		• Slot 2 LSN = LCN × 2
	• Quick Example: If LCN 1 is 461.6125 MHz, enter LSN 1 = 461.6125 MHz (Slot 1) and LSN 2 = 461.6125 MHz (Slot 2). If LCN 2 is 462.1125 MHz, enter LSN 3 = 462.1125 MHz and LSN 4 = 462.1125 MHz.
