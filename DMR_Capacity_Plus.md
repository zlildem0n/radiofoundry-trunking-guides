
Monitoring Motorola Capacity Plus in RadioFoundry

Motorola Capacity Plus (Cap+) is Motorola's single-site (and multi-site Linked Capacity Plus) trunking system that does not use a continuous dedicated control channel. Instead, idle repeaters rotate a brief "rest channel" beacon and dynamically assign voice calls across available timeslots (TS1 and TS2).
Because Capacity Plus uses proprietary Motorola rest-channel signaling rather than the open ETSI DMR Tier III standard, you monitor it in RadioFoundry by scanning all repeater frequencies in Conventional DMR mode with Digital Monitor (DMon) turned on.

Step 1: Gather the Site's Repeater Frequencies & Color Code

Look up your local Capacity Plus (or Linked Capacity Plus) site on RadioReference and collect:
1. Repeater Frequencies (MHz): Record all listed repeater frequencies for the site (unlike Connect Plus or Tier III, Capacity Plus has no dedicated full-time control channel—every frequency carries voice traffic).
2. Color Code (0–15): Note the Color Code used by the site's repeaters (on some Linked Capacity Plus systems, each repeater frequency at the same site may use a different Color Code—verify each frequency's Color Code individually).
3. Talkgroup IDs (Optional): Because Digital Monitor (DMon) plays all active talkgroups automatically, pre-programming talkgroups is optional unless you want custom talkgroup names displayed on screen.

Step 2: Create Conventional DMR Channels

1. Open the RadioFoundry Codeplug Editor and read your radio or load your saved backup.
2. Go to the Channels tab and add each repeater frequency from the site as a separate channel:
	• Name: Give each repeater a clear label (e.g., Cap+ Ch 1, Cap+ Ch 2).
	• Mode: Select DMR (Conventional).
	• Color Code: Enter that frequency's Color Code (0–15).
	• RX Only: Check RX Only (TX Inhibit) to keep the radio strictly receive-only.
	• Digital Monitor (DMon): Enable Digital Monitor for both Timeslot 1 and Timeslot 2 (all talkgroups) so the radio immediately unmutes on whichever timeslot carries a call without needing pre-programmed talkgroups.

Step 3: Group Frequencies Into a Scan List

1. Go to the Scan Lists tab and click Add.
2. Name the list (e.g., Local Cap+ Site) and add all of the site's conventional DMR channels.
3. Assign that Scan List to the channels in your Zones tab and click Write to Radio (plus save a local backup copy of your codeplug).

Quick Troubleshooting

• Missing Replies Mid-Conversation: Capacity Plus assigns each transmission to whichever timeslot (TS1 or TS2) is currently designated as the rest channel—make sure Digital Monitor (DMon) is set to monitor both Timeslot 1 and Timeslot 2 on every frequency in the scan list.
• Hearing Audio on Some Frequencies but Not Others: On Linked Capacity Plus (LCP) sites, individual repeaters at the same tower often use different Color Codes—double-check each frequency's exact Color Code on RadioReference.
• Want Talkgroup Names Instead of Raw Numbers: Add the site's talkgroups as Group Call entries (decimal ID) in your Contacts tab—even with Digital Monitor (DMon) enabled, RadioFoundry matches incoming talkgroup IDs against your Contacts to display their names.
