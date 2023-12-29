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
     - **Solder Paste**: MG Chemical lead-free no-clean solder paste (P/N: 4900P-25G)

5. Reflow soldering
   - Align and place all components onto solder pads. Solder outer contacts using a soldering iron set to 650 C. 
   - For small, high-density components, including and especially Omnetics analog connectors, use fixturing jig to hold and align component to PCB. 
     - Place Omnetics connector into fixture using guide-posts for placement and support. Hold in place with adhesive tape.
     - Slide PCB into jig underneath connector legs. Align with aid of stereoscope. Screw clips into place to secure PCB and to press connector legs firmly onto solder pads. 
   - Set the hot air gun to 350 C and 50 sccm air flow. Heat solder pads until all solder visibily reflows. 
     - When using fixturing jig, allow assembly to cool then unscrew and remove clips (begining with fixturing clip on PCB), then remove. 
   - For multi-sided PCBs, flip upside-down and repeat. 
     - **Equipment**: SRA Soldering Products hotair rework gun, P/N: AO852A++

6. PCB Cleaning
   - Spray all solder joints with Chemtronics flux-off, lead-free flux remover (P/N: ES1697)
   - Clean PCBs in ultrasonic bath of isopropanol alochol for 5 minutes
   - Clean PCBs in ultrasonic bath of deionized water for 5 minutes
   - Blow dry

</details>
<details><summary>
<H3>Parylene Deposition</H3></summary>

7. Parylene coating
   - Using PTFE tape, cover the bond pads, faces of all connectors, vias for ground/reference wire attachment, and any other surface needed to be de-insulated. 
   - Cover PCB with approx. 10 microns of Parylene C.  [See Parylene C Deposition Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/Parylene-Chemical-Vapor-Deposition). 
     - **Masking Tape**: PTFE tape, 0.005"  thick, 0.0015" thick silicone adhesive

</details>
<details><summary>
<H3>Component potting & solder attachments</H3></summary>

8. Pot connectors
     - **Epoxy**: Epotek MED-302-3M medical grade epoxy P/N: MED-302-3M
   - Mix and degas two-part epoxy (10:4.5 mixture). Load into dispenser barrel. 
     - Degas epoxy in vacuum bell jar for 1 hour.
   - Dispense epoxy using Performus III smart dispenser, applying a thick layer to the solder legs of connectors
     - Set dispenser to ~15 PSI
     - Use 23 gauge luer-stub
   - After approx. 15 minutes check if epoxy has settled and if necessary reapply
   - Allow to cure at room temperature (overnight)
   - For two-sided PCBs, flip upside-down and repeat

9. Solder ground wires
     - **Ground wires**: A-M Systems 0.003" bare, 0.0055" coated, annealed stainless steel wire P/N: 790900
   - Cut 8-10 cm lengths of stainless steel wire (2 per PCB) and remove insulation from both ends (2.5 cm) using stainless steel VWR scissors
   - Thread wire through plated-through hole till insulated region is almost touching the PCB. 
   - Applying rosin flux using a microswab and solder. 
   - Trim excess wire protruding from underside of PCB using scissors or x-acto knife.
</details>

<details><summary>
<H3>Polymer ultrasonic on bump bonding</H3></summary>

10. Alignment
   - Place clean MEA face down on top of PCB.
   - Using stereoscope, align contact pads on MEA to PCB bond pads. Place small pieces of  PTFE tape on corners using tweezers. 
     - Tape can be laser cut to create proper shape such that tape contours to Parylene connector region.
     - **Adhesive Tape**: PTFE tape, 0.005"  thick, 0.0015" thick silicone adhesive
   - Ensure Parylene MEA lies as flat as possible to PCB

11. Ultrasonically weld contacts to PCB
   - Using an ultrasonic ball bonder or wedge bonder with a tape-automated-bonding (TAB) tool attachment weld each contact pad on the Parylene MEA to the corresponding PCB pad, using the flattened gold studs as an intermediary. Each pad will be hit twice with the two separate settings below. Both studs are hit at the same time. 
     - **Stage Temperature**: 60 C
     - **Tool**: Hybond Model 572A
     - **Tool Attachment**: TAB tool attachment S/N 7045W-TI-10050-3/4-M
   - Step 1
     - **Ultrasonic Power**: 8 units
     - **Time**: 3.0 units
     - **Force**: 7.0 units
   - Step 2
     - **Ultrasonic Power**: 9.0 units
     - **Time**: 4.5 units
     - **Force**: 6.0 units

</details>

<details><summary>
<H3>Underfill & Overfill</H3>
</summary>

12. Underfill
   - Underfill the region between the Parylene MEA and the PCB using a thin epoxy
     - **Epoxy**: Epotek MED-301 medical grade epoxy P/N: MED-301
   - Mix two-part epoxy (20:5 mixture). Place in small container or weigh-boat
   - Using a 32 guage luer-stub or similar size needle, apply small drops of epoxy to the edges/corners of Parylene and allow to underfill by diffusion. 
   - Allow to cure at room temperature, than carefully remove PTFE tape. 

13. Overcoat
     - **Epoxy**: Epotek MED-302-3M medical grade epoxy P/N: MED-302-3M
   - Place small strip of PTFE tape along the edge of the PCB, where the MEA protrudes, to prevent epoxy from flowing toward selectrodes. 
   - Mix and degas two-part epoxy (10:4.5 mixture). Load into dispenser barrel. 
     - Degas epoxy in vacuum bell jar for 1 hour.
   - Dispense epoxy using Performus III smart dispenser, applying a thin layer to the entire PCB surface
     - Set dispenser to ~15 PSI
     - Use 23 gauge luer-stub
   - After approx. 30 minutes check if epoxy has settled and if necessary reapply
   - Allow to cure at room temperature (overnight)
   - For two-sided PCBs, flip upside-down and repeat

</details>