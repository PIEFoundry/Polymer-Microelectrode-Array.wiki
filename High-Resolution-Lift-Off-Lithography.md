**Tweezers**: Use Teflon coated or plastic tweezers that are new or very clean, to avoid trapping dirt/impurities under first Parylene layer
***
1. Drybake wafer (PxC only)
   - The aim of this step is to improve photoresist adhesion to Parylene by removing moisture.
   - Bake the wafers in a vacuum oven at approximately 60 °C, under light vacuum (~½) atm and constant N2 flow. 
   - To achieve this, <u>slowly</u> open the vacuum valve while increasing nitrogen flow. 
Allow wafers to bake for > 15 minutes. 
     - **Time**: > 15 minutes
     - **Temperature**: 60 C
     - **Pressure**: 15" Hg
     - **Flow**: 15 SCCM nitrogen
     - **Tool**: Cascade Tek or Lindberg Blue vacuum oven

2. Mask Clean
   - **Safety**: When handling Nanostrip or Piranha perform all steps in the ‘Acid Hood’. Wear full acid PPE: Apron, Mask, and Large Green Gloves. Keep hood sash below the height of any containers used. 

   - Fill the glass ‘Piranha Only’ beaker with a shallow layer of Nanostrip, just enough to cover a glass lithography mask (~⅛”). Place on top of a hotplate set to 60 °C. Set old hot plate to 60 C.
Prepare two HDPE trays with DI while you wait for hotplate to heat. 
   - Using the ‘Piranha’ tweezers (no teflon, no plastic), carefully place your mask (feature side up) in the mask holder and then the mask holder into the glass beaker. 
Wait > 10 minutes
   -Carefully transfer the mask into the first tray and rinse briefly. Transfer to the second bath and rinse 5x with DI water. Rinse tweezers thoroughly as well. 
   - Blow mask dry with N2 

   - Turn off hotplate and allow Nanostrip to cool to room temperature. 
   - **Disposal**: After cooling to room temperature carefully pour nanostrip into waste bottle using glass funnel. Triple rinse beaker. Triple rinse HDPE trays.

3. Photoresist spin (AZ 5214)
   - Spin AZ 5214 photoresist to a thickness of ~1.2 microns
   - <u>Use at least three dummy spins</u>
   - Place the wafer in the spinner using the wafer centering tool. Deposit 2.5 mL of resist in the center of the wafer from pre-prepared 3 mL syringe.
     - **Recipe**: Program L
     - **1st Spin Speed**: 500 RPM
     - **1st Spin Time**: 5 seconds
     - **2nd Spin Speed**: 4200 RPM
     - **2nd Spin Time**: 40 seconds
     - **2nd Spin Acceleration**: 8 A.U (1088 RPM)
     - **Tool**: Laurell Spinner WS-400/500B
   - Note: Spin speed may need to be varied between 3000-4500 RPM depending on Parylene C surface adhesion; Calibrate recipe based on thickness measurement of resist. 

4. Softbake
   - Bake the wafer on hotplate for 1 minute @ 110 °C Confirm temperature with IR gun. Typically requires setting hot plate at 119 °C.
   - Wafer should be placed in the center of the hot plate with the flat facing forward. Use heat shield around hot plate. 
   - After baking store the wafer in black wafer storage box. 
     - **Time**: 60 seconds
     - **Temperature**: 110 °C
     - **Tool**: Lithography hood hotplate

5. First Exposure
   - Set UV lamp; clean chuck and mask holder; place mask in holder using mask holder vacuum and clips.
   - Set lamp to 12.5 mW/cm^2 
   - Set timer to 3.4 s → 42 mJ/cm^2 (measured i-line 365 nm)
   - Expose under hard contact
   - No o-ring
     - **Exposure Dose**: 42 mJ/cm^22
     - **Time (typ.)**: 3.4 s
     - **Intensity (typ.)**: 12.5 mW/cm^2
     - **Mode**: Hard Contact
     - **Tool**: OAI Mask Aligner Series 200
<details><summary>
<b>Detailed steps for hard contact without alignment</b>
</summary>

     - Load mask
     - Turn ON mask vacuum and place set screws
     - Clean mask with nitrogen
     - Load wafer
     - Turn ON substrate vacuum
     - Clean wafer with nitrogen
     - Turn ON nitrogen purge
     - Lower mask
     - Raise wafer till flush with mask
     - Turn OFF substrate vacuum
     - Turn ON hard contact
     - Turn OFF nitrogen purge
     - Wait ~30 seconds; you should see clear Newton rings at the interface of the wafer and mask. 
     - Expose
     - Turn ON nitrogen purge and wait ~30 seconds
     - Turn OFF hard contact
     - Turn ON substrate vacuum
     - Lower wafer chuck
     - Raise mask
     - Turn OFF substrate vacuum
</details>

6. Image reversal bake
   - Bake the wafer on hotplate for 63 seconds @ 110 °C Confirm temperature with IR gun. Typically requires setting hot plate at 119 °C.
   - Wafer should be placed in the center of the hot plate with the flat facing forward. Use heat shield around hot plate. 
     - **Time**: 63 seconds
     - **Temperature**: 110 °C
     - **Tool**: Lithography hood hotplate

7. Flood expose
     - **Exposure Dose**: 280 mJ/cm^22
     - **Time (typ.)**: 23.3 s
     - **Intensity (typ.)**: 12.5 mW/cm^2
     - **Mode**: Flood (no mask)
     - **Tool**: OAI Mask Aligner Series 200

8. Develop
   - After exposure, immediately place wafer in bath of DI water to avoid heating/reduce gas bubble formation for 2 minutes
   - Prepare developer bath: 1:4 ratio of AZ340 to DI H2O in a shallow plastic tray marked for developer use
40 mL of developer and 160 mL of DI H2O for 200 mL total 

   - Place wafer in developer and apply mild agitation for 18 seconds
   - Quench in wafer in DI bath and rinse gently 5x
   - Blow wafer dry with nitrogen

9. Inspect
   - Check feature marks, alignment marks under microscope with yellow light filter
   - Check resist thickness, should be 1.1-1.3 microns
