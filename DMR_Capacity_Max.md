
Setting Up Motorola Capacity Max in RadioFoundry

Motorola Capacity Max (CapMax) is Motorola's enterprise DMR Tier III trunking platform. Because it is built on the ETSI DMR Tier III standard, RadioFoundry can natively trunk-track Capacity Max sites—often requiring one extra checkbox (Accept Invalid CRC) when a system modifies its control-channel checksums.

Step 1: Gather Your Site Information

Look up your local Capacity Max site(s) on RadioReference and collect:
1. Control Channel Frequencies (MHz): The active Time-Slot Control Channel (TSCC) and any alternate control channels for your site(s). Current RadioFoundry firmware hunts all programmed control channels in batches of 4 (past the old 8-channel limit), ordered closest-to-farthest.
2. Color Code (0–15): The repeater Color Code for the control channel.
3. Talkgroup IDs (Decimal — Optional if Using "Follow All"): The decimal Talkgroup IDs (TGID) you want to monitor. If you don't want to manually enter talkgroups, you can skip creating Contacts/RX Group Lists and simply check Follow every group of the system on your Capacity Max channel to hear all unencrypted traffic on the site.
4. Channel Plan / LSNs (If Required): Check whether the system broadcasts explicit frequencies over the air or uses Logical Channel Numbers (LCN / LSN).

Step 2: Create the DMR Tier III System

1. Open the RadioFoundry Codeplug Editor and read your radio or load your saved backup.
2. Go to the Systems tab, select DMR Tier III, and click Add.
3. Configure the system:
	• Name: Give the system a clear label (e.g., Local CapMax or MADRN Regional).
	• Color Code: Enter the site's Color Code (0–15).
	• Control Channels: Enter the primary control channel first, followed by any alternate or neighboring-site control channels (ordered closest to farthest).
	• Registration / TX Mode: Set to Never (listen only) for passive scanning (recent firmware allows listen-only Tier III reception even with a blank DMR Radio ID).

Channel Plan & LSNs (When Entering Just the Control Channel Isn't Enough)

• When Entering Only the Control Channel (CC) Works:
	• If the system broadcasts explicit frequencies in its grant messages (or uses a standard band plan), RadioFoundry automatically tunes voice calls using only the control channel frequency.
• When You Must Enter the Channel Plan (LSN + RX Frequency):
	• Many Capacity Max systems only broadcast Logical Channel Numbers (LCN) or Logical Slot Numbers (LSN) over the control channel without sending the actual MHz frequency.
	• If your radio locks onto the control channel (shows active talkgroup grants) but never tunes to voice audio, open the system's Channel Plan table in the Codeplug Editor and enter each repeater's LSN and RX Frequency.
• How to Convert RadioReference LCN to RadioFoundry LSN:
	• RadioReference usually lists repeater LCNs (1, 2, 3...), whereas Capacity Max / Tier III systems assign grants by LSN (Logical Slot Number):
		• Slot 1 LSN = (LCN × 2) - 1
		• Slot 2 LSN = LCN × 2
	• Quick Example: If LCN 1 is 461.6125 MHz, enter LSN 1 = 461.6125 MHz (Slot 1) and LSN 2 = 461.6125 MHz (Slot 2). If LCN 2 is 462.1125 MHz, enter LSN 3 = 462.1125 MHz and LSN 4 = 462.1125 MHz.

Step 3: Add Talkgroups and an RX Group List (Optional if Using "Follow All")

1. Go to Contacts and add each target talkgroup as a Group Call with its decimal ID.
2. Go to RX Group Lists, click Add, name the list, and add up to 32 Group Call contacts.

Step 4: Create the Channel, Enable Accept Invalid CRC, and Assign a Zone

1. Open the Channels tab and select Add.
2. Set Mode to DMR Tier III, link your Capacity Max system, and check RX Only.
3. Choose Which Talkgroups to Follow:
	• Single Talkgroup: Select it in Contact and leave RX Group List blank.
	• Multiple Specific Talkgroups (Recommended): Pick your RX Group List (the radio follows both the channel's Contact and every talkgroup in the RX Group List) and leave Follow every group of the system unchecked.
	• All Site Activity (Follow All / Discovery Mode): Check Follow every group of the system to monitor all unencrypted calls without needing any Contacts or RX Group Lists.
4. Important for Capacity Max: Turn on Accept Invalid CRC if the radio stays on "Searching" or drops calls mid-transmission (showing "In call"). Capacity Max sites commonly alter checksums on control and embedded voice Link Control (LC) frames, and this setting lets RadioFoundry decode them while forcing receive-only operation.
5. Place the channel into a Zone and select Write to Radio (plus save a local codeplug backup).

Multi-Site Roaming (Moving Between Capacity Max Towers)

RadioFoundry supports multi-site roaming on DMR Tier III and Capacity Max systems in two ways:
1. Program All Nearby Site Control Channels (Closest to Farthest):
	• Add the primary control channel (TSCC) for every Capacity Max tower in your travel area into the same DMR Tier III system, ordered from closest/strongest to farthest.
	• When you drive out of range of your current site (or signal drops below the roaming threshold), the radio automatically hunts across your programmed control channels (in batches of 4 across the entire list) until it acquires a stronger site.
	• Note on Channel Plans: If multiple Capacity Max sites in the same system share one Channel Plan table, make sure every site's repeater LSNs and RX frequencies are included (or verify that the system broadcasts explicit frequencies over the air).
2. Over-the-Air Neighbor (Adjacent Site) Announcements:
	• Capacity Max control channels periodically broadcast adjacent-site (C_BCAST) messages advertising neighboring towers and their Color Codes.
	• Recent RadioFoundry firmware remembers up to 16 adjacent sites learned over the air (along with each neighbor site's announced Color Code), allowing the radio to check advertised neighbor towers first when your current site fades.
	• Tip: If a neighboring site uses a different Color Code than your home site, RadioFoundry automatically uses the neighbor's announced Color Code when hunting it—or you can program that tower's control channel directly into your system list so it is always available even before an adjacent-site broadcast arrives.

Quick Troubleshooting

• Stuck on "Searching" or Dropping Calls Mid-Transmission (Showing "In Call"): Turn on Accept Invalid CRC on the channel (and make sure you are running recent main firmware).

• Locks Onto Control Channel With No Voice Audio: Enter both Slot 1 ((LCN × 2) - 1) and Slot 2 (LCN × 2) LSN + RX Frequency rows in the system's Channel Plan table.

• Won't Roam to a Neighbor Tower With a Different Color Code: Add that neighbor tower's control channel frequency directly to your system's Control Channels list (so the radio doesn't have to wait for an over-the-air adjacent-site broadcast to learn its Color Code).
