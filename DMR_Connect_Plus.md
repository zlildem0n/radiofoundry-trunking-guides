NOT SUPPORTED BY THE FIRMWARE AS 12/23/2026

Monitoring Motorola Connect Plus in RadioFoundry

Motorola Connect Plus (Conn+) uses a proprietary Motorola control-channel protocol rather than the open ETSI DMR Tier III standard. Because RadioFoundry's trunk-tracker does not follow Connect Plus control channels natively, you monitor Connect Plus sites by scanning their repeater voice frequencies in Conventional DMR mode with Digital Monitor (DMon) turned on.

Step 1: Gather the Site's Repeater Frequencies

Look up your local Connect Plus site on RadioReference and note:
1. Repeater Frequencies (MHz): Record all listed voice repeater frequencies for the tower (skipping the dedicated full-time control channel if one frequency carries continuous non-stop data).
2. Color Code (0–15): Note the Color Code used by the site's repeaters.

Step 2: Create Conventional DMR Channels

1. Open the RadioFoundry Codeplug Editor and go to the Channels tab.
2. Add each voice frequency from the site as a separate channel:
	• Name: Label each frequency (e.g., Conn+ Ch 1, Conn+ Ch 2).
	• Mode: Select DMR (Conventional).
	• Color Code: Enter the site's Color Code (0–15).
	• RX Only: Check RX Only (TX Inhibit).
	• Digital Monitor (DMon): Enable Digital Monitor for both Timeslot 1 and Timeslot 2 so the radio plays active calls on either slot without requiring pre-programmed talkgroups.

Step 3: Group Frequencies Into a Scan List

1. Go to the Scan Lists tab and click Add.
2. Name the list (e.g., Local Conn+ Site) and add all of the site's conventional DMR voice channels.
3. Assign that Scan List to the channels in your Zones tab and click Write to Radio.
