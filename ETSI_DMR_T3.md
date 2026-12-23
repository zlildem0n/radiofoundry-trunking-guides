

1. ETSI DMR Tier III (Standard Open Trunking)

Standard DMR Tier III networks use a dedicated Time-Slot Control Channel (TSCC) following the open ETSI standard.

How to Program It

1. Create the System (Systems tab):
	• Select DMR Tier III and click Add.
	• Enter the Control Channel frequencies (recent firmware searches all programmed control channels in batches of 4, ordered closest-to-farthest) and the site's Color Code (0–15).
	• Set Registration / TX Mode to Never (listen only) for passive monitoring (recent firmware allows listen-only Tier III reception even with a blank DMR Radio ID).
2. Add Talkgroups (Contacts & RX Group Lists):
	• Add your target talkgroups as Group Call contacts (decimal ID) and group them into an RX Group List.
3. Create the Channel (Channels tab):
	• Set Mode to DMR Tier III (or Trunked DMR), select your Tier III system, enable RX Only, and assign your RX Group List (or enable Follow every group of the system for discovery).
	• Leave Accept Invalid CRC OFF on standard ETSI Tier III systems.

2. Motorola Capacity Max (CapMax)

Motorola Capacity Max is Motorola's Tier III-compliant trunking platform, though many systems alter the CRC checksum on their control-channel (TSCC) frames.

How to Program It

1. Set Up as DMR Tier III: Follow the exact same DMR Tier III system, contact, and channel steps above (with Registration / TX Mode set to Never (listen only)).
2. If the Radio Sits Stuck on "Searching":
	• Open the channel's settings in the Codeplug Editor and turn Accept Invalid CRC ON (this automatically locks the channel into RX-only mode).
	• Enabling Accept Invalid CRC lets RadioFoundry decode Capacity Max control channels and repeated voice Link Control (LC) headers that use Motorola's modified checksum.
