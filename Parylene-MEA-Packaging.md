This page documents the PCB assembly and MEA packaging processes used in standard PIE Foundry manufacturing of Parylene C based microelectrode arrays . Current as of: 2024/12/28
***
<H3>Overview</H3>
This protocol outlines the procedure for preparing printed circuit boards (PCBs) for packaging with PIE Foundry neural probes. The process entails sanding & finishing the PCB board, screen-printing solder paste for soldering, attaching components with reflow soldering, and potting components for mechanical strength and insulation.  
<details><summary>
<H3>PCB Preparation</H3></summary>


1. Separate, sand, and clean PCBs
   - Note: This step is for FR-4 PCBs only. For polyimide (flex) PCBs please skip to next section
   - Separate PCB from panel.
   - Sand edges with 400 grit sandpaper (or similar). Apply even force to keep edges flat. 
   - Clean PCBs in ultrasonic cleaner: 10 minutes isopropanol, 10 minutes water. Blow dry and then store.
2. PCB 'bumping' 
   - Using an ultrasonic ball bonder place two side-by-side gold bump/student on each PCB pad
     - **Stage Temperature**: 60 C
     - **Ultrasonic Power**: 120 mW
     - **Time**: 180 miliseconds
     - **Force**: 14 grams
     - **EFO Power**: 29 arbitrary units
     - **Pull Length**: 02 units
     - **Tail Length**: 30 units
     - **Loop Height**: 010 units
     - **Tool**: Hybond Model 626
3. PCB 'coining' 
   - Using an ultrasonic ball bonder or wedge bonder with a tape-automated-bonding (TAB) tool attachment flatten and level each gold stud into a 'coin' or 'waffle'. Each stud will be hit twice with the two separate settings below.
     - **Stage Temperature**: Room Temperature
     - **Tool**: Hybond Model 572A
     - **Tool Attachment**: TAB tool attachment S/N 7045W-TI-10050-3/4-M
   - Step 1
     - **Ultrasonic Power**: 3 units
     - **Time**: 4.4 units
     - **Force**: 5.0 units
   - Step 2
     - **Ultrasonic Power**: 3.4 units
     - **Time**: 4.4 units
     - **Force**: 7.0 units
</details>
<details><summary>
<H3>Component/Connector Soldering</H3></summary>

4. Apply solder paste
   - Remove solder-paste from refrigerator and allow to reach room temperature (wait approx. 20 minutes)
   - Connect solder-paste dispenser to Performus III smart dispenser.
   - Attach 25 gauge luer stub, 4 mm in length (may be necessary to cut luer stub tip short).
   - Set Performus to ~15 PSI; this value may decrease as paste warms.
   - Coat each contact pad on the PCB with a small dot of solder paste. Use stereoscope to align/confirm. Paste should be dispensed in one clean motion for each pad. 
     - **Equipment**: Performus III smart dispenser
     - **Solder Paste**: MG Chemical lead-free no-clean solder paste (S/N: 4900P-25G)
</details>