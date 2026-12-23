The core difference comes down to how the radio handles control channels, site-specific NACs, and talkgroup filtering—single-site systems lock onto one local tower or simulcast cell, whereas multi-site systems hunt across multiple distinct towers with potentially different NACs and roaming needs.
Here is a clean, Markdown-ready comparison page (System_Comparison.md) you can drop straight into your radiofoundry-trunking-guides repository:

Single-Site vs. Multi-Site vs. Simulcast P25 Systems

Understanding how your local P25 system is built determines how you should program it in RadioFoundry. Even though all three use P25 Trunking (P25T) mode, each setup behaves differently on the air.

Side-by-Side Comparison


Feature	Single-Site P25	Simulcast Cell (P25)	Multi-Site / Regional P25
Tower Layout
	1 standalone tower	Multiple towers sharing the exact same frequencies at the same time	Multiple separate towers, each with its own frequencies
Typical Example
	Single municipal or county tower	Countywide 700/800 MHz or UHF public safety cell	Statewide network (like PA-STARNet) or regional multi-county system
Control Channels
	1 primary (c) + 1–3 alternates (a)	1 shared primary (c) + alternates (a) across all towers in the cell	Many primary (c) control channels across different towers
NAC Setting
	Site's exact 3-digit hex NAC	Cell's exact 3-digit hex NAC	F7E (wildcard) today, or per-site NACs once PR #1791 merges
WACN & System ID
	Optional (good practice)	Optional (good practice)	Strongly recommended so F7E never locks onto a neighboring network
Main RF Challenge
	Fringe distance / weak signal	Multipath timing overlap & front-end overload	Control-channel hunt time & locking onto distant towers
Best Antenna / RF Tip
	Standard or higher-gain antenna	Shorter antenna or 10–15 dB inline SMA attenuator	Order control channels closest-to-farthest


Key Differences Explained


1. Single-Site P25 (One Tower, One Set of Frequencies)

• How it works: One transmitter site covers a town, campus, or small county.
• RadioFoundry setup: Enter the site's exact NAC and its primary + alternate control channels. Because there is only one site, the radio acquires the control channel almost instantly.

2. Simulcast P25 (Multiple Towers Acting Like One Site)

• How it works: Several towers around a county broadcast the exact same control and voice frequencies simultaneously so subscriber radios never have to switch frequencies while driving.
• Why it feels different: To your radio's codeplug, a simulcast cell is programmed just like a single-site system (one NAC, one control-channel list). However, on the RF side, overlapping signals from nearby and distant towers cause multipath distortion—making attenuation (10–15 dB) or a stubby antenna much more effective than high-gain antennas.

3. Multi-Site / Regional P25 (Many Towers, Different Frequencies)

• How it works: A statewide or multi-county network links dozens of separate mountain-top or regional towers, each transmitting on its own unique frequencies and often its own NAC.
• RadioFoundry setup:
	• Control Channels: Program only each tower's primary (c) control channel, ordered closest-to-farthest (recent firmware searches all programmed control channels past the old 16-channel cap).
	• Talkgroup Routing: Wide-area networks only broadcast a talkgroup on towers where an authorized radio is actively affiliated—so a state agency talkgroup active two counties away will not play on your local tower unless a unit is affiliated locally.
	• Two-Tier Strategy: Use one combined regional system with an RX Group List (Follow every group OFF) for clean daily listening, and separate single-site systems (Follow every group ON) when hunting for new talkgroups.
