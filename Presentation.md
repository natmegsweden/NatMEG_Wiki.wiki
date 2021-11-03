# Presentation

For an extended manual on Presentation software, see [Neurobs help page](https://www.neurobs.com/presentation/docs/index_html), this page is only fo NatMEG specific configurations.


## Setting up the response buttons

1. Add the input ports you want to your experiment.

> You need an input port which is **port6** for the fORP-buttons response pads. Select the Response Device and configure the port settings.

![Port settings](https://github.com/natmegsweden/NatMEG_Wiki/raw/main/wiki_images/pres_port_in_settings_small.jpg)

2. Add output ports

> Here **port0** is Button pad 1 and **port4** is Button pad 2

![Port input settings](https://github.com/natmegsweden/NatMEG_Wiki/raw/main/wiki_images/pres_port_out_settings_small.jpg)

3. Add response buttons

> Here you need to add active buttons to the experiment, both from  the Button pads and from the keyboard, should you need it.

![Port button settings](https://github.com/natmegsweden/NatMEG_Wiki/raw/main/wiki_images/pres_response_settings_small.jpg)

| DIGITAL LINES	| 	Port num	|	Port name	|	Port function	|	Comment	|	 Bit line 1 | Bit line 2 | Bit line 3	| Bit line 4	| Bit line 5	| Bit line 6	| Bit line 7	| Bit line 8  |
| ------------- | ----------- | --------- | ------------- | ------- | ----------- | ---------- | ---------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| PCIe-6509			|   	0 			| MEG (1-8) |	Transmit: Event triggers to MEG acquisition system | Connects to STI101, lines 1-8 (STI001-008)	| STI001	| STI002	| STI003 | 	STI004 | 	STI005 |  STI006 | 	STI007 | 	STI008 |
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
|PCIe-6509	|1	|AudioFile	|Transmit	|AudioFile sound stimulator	|Valve 1 ch1	|Valve 1 ch2|	Valve 1 ch3	|Valve 1 ch4	|Valve 2 ch6	|Valve 2 ch7|	Valve 2 ch8	|Valve 2 ch9|
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
|PCIe-6509	|2	|CCS trig + AF trig	|Transmit	|Triggers CCS stimulators 1&2, Triggers AudioFile |	BNC 1 |	BNC 2|	BNC 3|
|||||| Aux 3	| Aux 4 |	Line 1
||||| Functions?	| ok | 	ok	| ok	| ?	| ?	| ?	| ?	| ? |
|PCIe-6509|	3	|PAM	|Transmit	|Pneumatic valves; PAM, membranes, brush robot	|Valve 1 ch1	|Valve 1 ch2|	Valve 1 ch3	|Valve 1 ch4	|Valve 2 ch6	|Valve 2 ch7	|Valve 2 ch8|	Valve 2 ch9|
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
|PCIe-6509	|4	|MEG (9-16)	|Transmit: Event triggers to MEG acquisition system|	Connects to STI101, lines 9-16 (STI009-016)|	STI009	|STI010	|STI011	|STI012	|STI013	|STI014|	STI015|	STI016|
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
|PCIe-6509	|5	|RealTime	|Receive|	Connected to LPT5 for MatLab > Presentation interaction	|Bit 1	|Bit 2	|Bit 3	|Bit 4	|Bit 5	|Bit 6	|Bit 7	|Bit 8|
||||| Functions?	| ? | ?	|?	| ?	| ?	| ?	| ?	| ? |
|PCIe-6509	|6	|fORP	|Receive	|2x4 response pads Connects to STI102, ch 9-16|	Left Blue	|Left Yellow|	Left Green|	Left Red|	Right Blue|	Right Yellow|	Right Green|	Right Red|
||||| | STI102 Ch 9	|STI102 Ch 10	|STI102 Ch 11	|STI102 Ch 12	|STI102 Ch 13	|STI102 Ch 14	|STI102 Ch 15	|STI102 Ch 16|
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
|PCIe-6509	|7	|FIB OPT	|Receive	|"Ch 1-5 Fiber-optic gadgets Connects to STI102, ch 1-5"|	Ch 1	| Ch 2	| Ch 3	| Ch 4 |	Ch 5|
|||||| STI102 Ch 1	 | STI102 Ch 2	 | STI102 Ch 3	 | STI102 Ch 4	 | STI102 Ch 5	 | STI102 Ch 6
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| not in use
|||||||||| | | CCS#1	|CCS#2
|PCIe-6509	|7	|FIB OPT	|Receive	|Ch 7-8 CCS stimulation, Connects to STI102, ch 7-8 ||||||| STI102 Ch 7	|STI102 Ch 8|
|||||Functions?	|||||||ok	|ok|
|LPT|	1	|EyeLink	|"Transmit: Event triggers to EyeLink acquisition system "	| Bit 1-8 |	Bit 1 |	Bit 2 |	Bit 3 |	Bit 4 |	Bit 5 |	Bit 6 |	Bit 7 |	Bit 8 |
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
|LPT	|5	|MatLab/Realtime|	Transmit	|Connected to PCIe-5 for MatLab > Presentation interaction |	Bit 1 |	Bit 2 |	Bit 3 |	Bit 4 |	Bit 5 |	Bit 6 |	Bit 7 |	Bit 8 |
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
AUX/MISC |	1	|AUX/MISC	|Transmit/Receive	|BNC link btw Stimulation & MSR cabinet | Aux 3	| Aux 4	| Aux 5	| Aux 6	| Aux 7	| Aux 8	| Aux 9	| Aux 10 |
||||| Functions?	| ok | 	ok	| ok	| ok	| ok	| ok	| ok	| ok |
