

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
