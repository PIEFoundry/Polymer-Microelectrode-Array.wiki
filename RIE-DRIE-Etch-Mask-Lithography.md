1. Clean Parylene coated wafers
   - Solvent clean wafers in sequential baths of room temperature acetone, isopropanol, and DI water. Blow dry. Solvent clean may be skipped if the wafer was cleaned recently as the final step from a previous process.

   - Expose wafers to oxygen plasma
     - **Time**: 300 seconds
     - **Temperature**: Room temperature
     - **Pressure**: 125 mTorr
     - **Power**: 100 W
     - **Flow**: 30 SCCM O2
     - **Tool**: YES Asher

2. Dry-bake Parylene wafers
   - The aim of this step is to improve photoresist adhesion to Parylene by removing moisture.
   - Bake the wafers in a vacuum oven at approximately 60 °C, under light vacuum (~½) atm and constant N2 flow. 
Allow wafers to bake for > 15 minutes. 
     - **Time**: > 15 minutes
     - **Temperature**: 60 C
     - **Pressure**: 15" Hg
     - **Flow**: 15 SCCM nitrogen
     - **Tool**: Cascade Tek or Lindberg Blue vacuum oven

3. Photoresist spin (AZ 12XT-20PL-15)
   - Spin AZ 12XT-20PL-15 photoresist to a thickness of 14-15 microns
   - <u>Use at least three dummy spins</u>
   - Place the wafer in the spinner using the wafer centering tool. Deposit 2.5 mL of resist in the center of the wafer from pre-prepared 3 mL syringe.
     - **Recipe**: Program T
     - **1st Spin Speed**: 500 RPM
     - **1st Spin Time**: 10 seconds
     - **1st Spin Acceleration**: 5 A.U.
     - **2nd Spin Speed**: 2000 RPM
     - **2nd Spin Time**: 45 seconds
     - **2nd Spin Acceleration**: 8 A.U (1088 RPM)
     - **Tool**: Laurell Spinner WS-400/500B
4. Edge bead removal: See EBR protocol

5. Softbake
   - Bake the wafer on hotplate for 3 minute @ 110 °C Confirm temperature with IR gun. Typically requires setting hot plate at 119 °C.
   - Wafer should be placed in the center of the hot plate with the flat facing forward. Use heat shield around hot plate. 
     - **Time**: 3 minutes
     - **Temperature**: 110 °C
     - **Tool**: Lithography hood hotplate
6. Align and expose
   - Set UV lamp; clean chuck and mask holder; place mask in holder using mask holder vacuum and clips.
   - Set lamp to 10 mW/cm^2 
   - Set timer to 18.5 s → 185 mJ/cm^2 (measured i-line 365 nm)
   - Expose under soft contact
   - No o-ring 
     - **Exposure Dose**: 185 mJ/cm^22
     - **Time (typ.)**: 18.5 s
     - **Intensity (typ.)**: 10 mW/cm^2
     - **Mode**: Soft Contact
     - **Tool**: OAI Mask Aligner Series 200
<details><summary>
<b>Detailed steps for soft contact with alignment</b>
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
