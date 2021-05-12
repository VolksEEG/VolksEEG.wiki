# Phase 0: Proof of Concept
We will develop a relatively simple prototype EEG device with minimum overhead from planning tasks nd other process such as requirements generation, risk analysis, formal verification testing, etc. The general goal here is to have a baseline for further discussion and planning, e.g., 
1. Something that we and others can look at that says "Yup, this looks like an EEG", which builds some confidence that the project is do-able
2. Initial evaluation by clinical types: what do they want (beyond functionality mandated by regulations, standards, etc.)?
3. Getting a better idea of effort and risks. For example, can we easily stream over USB and display waveforms in real time? Or are we finding challenges?

A few of these devices might be assembled and shared with medical researchers to obtain feedback for future refinement. 

# Phase 1: Research Device
We will develop and produce a small quantity of devices (10? 20?) for use in medical research. This will be an "[MVP](https://en.wikipedia.org/wiki/Minimum_viable_product)" device generally capable of [IRB](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/institutional-review-boards-frequently-asked-questions) approval, e.g., it is electrically safe for use with humans, is demonstrated to work as claimed, etc. Hardware and software will be fully open source, and the hardware will accept/support user updates of software and firmware.

Development will follow a process that is rigorous (requirements, specifications, verification test, etc) with regard to those items that are critical for IRB approval, which we currently (primarily) believe to be electrical safety.

