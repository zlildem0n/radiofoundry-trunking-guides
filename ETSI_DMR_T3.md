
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


Step 3: Add Talkgroups (Contacts) & an RX Group List

1. Go to the Contacts tab and add each talkgroup you want to monitor:
	• Name: Display label for the talkgroup (e.g., Dispatch, Operations).
	• Call Type: Must be set to Group Call (Private Call entries will not match standard group voice grants).
	• ID: Enter the decimal Talkgroup ID.
2. (Recommended for Monitoring Multiple Agencies on One Channel) Go to the RX Group Lists tab:
	• Click Add, name the list (e.g., Site Talkgroups), and add up to 32 Group Call contacts to the list.

Step 4: Create the DMR Tier III Channel & Assign a Zone

1. Go to the Channels tab and click Add.
2. Configure the channel:
	• Name: Display name shown on the radio's Home screen.
	• Mode: Select DMR Tier III.
	• System: Select the DMR Tier III system you created in Step 2.
	• RX Only: Check RX Only (TX Inhibit) for receive-only monitoring.
	• Accept Invalid CRC: Leave unchecked on standard open-standard ETSI Tier III systems.
	• Contact & RX Group List:
		• Assign your RX Group List (the radio follows both the channel's Contact and every talkgroup in the RX Group List) and leave Follow every group of the system unchecked, or
		• Check Follow every group of the system (Follow All) to hear all unencrypted talkgroups active on the site.
3. Go to the Zones tab and add your new DMR Tier III channel to a zone.
4. Click Write to Radio (and save a backup copy of your codeplug).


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



Quick Troubleshooting

• Locks Onto Control Channel (Shows Grants) With No Voice Audio: Enter the site's LSN + RX Frequency pairs in the system's Channel Plan table (Slot 1 LSN = (LCN × 2) - 1, Slot 2 LSN = LCN × 2).
• System Shows "Unavailable": Make sure you are running recent main firmware (which supports listen-only Tier III reception without a DMR Radio ID) or enter a valid 7-digit DMR ID in General Settings.
