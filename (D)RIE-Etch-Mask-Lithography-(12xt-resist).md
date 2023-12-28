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
4. Edge bead removal: [See EBR protocol.](https://github.com/PIEFoundry/Microfabrication/wiki/Edge-Bead-Removal)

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
   - Alternative exposure using Heidelberg Direct Write Laser 66+ tool
     - **Laser Power**: 230 mW
     - **Intensity**: 100%
     - **Filter**: 100%
     - **Exposure Count**: 2
     - **Focus Offset**: 0%
     - **Tool**: Heidelberg DWL 66+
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
     - Raise wafer till flush with mask (check with microscope, 2nd objective lens)
     - Turn ON ball lock
     - Lower sensitivity of the z-axis adjust to < 20 mA, then lower wafer slightly so it no longer contacts mask
     - Moving back and forth between left and right alignment marks, align the angle (theta) of the mask and wafer. 
     - Once wafer and mask are aligned in theta, ensure X and Y coordinates are aligned. 
     - Once satisfied, raise the wafer to contact, confirm alignment has not drifted. 
     - Expose
     - Lower wafer until no longer in contact
     - Raise sensitivity back to 25 mA, lower wafer fully
     - Raise mask
     - Turn OFF substrate vacuum; Turn OFF ball lock
</details>

7. Post Exposure Bake
   - Bake the wafer on hotplate for 1 minute @ 90 °C Confirm temperature with IR gun. Typically requires setting hot plate at 98°C.
   - Wafer should be placed in the center of the hot plate with the flat facing forward. Use heat shield around hot plate. 
     - **Time**: 1 minute
     - **Temperature**: 90°C
     - **Tool**: Lithography hood hotplate
8. Develop
   - Develop in bath of 726 MIF (undiluted) for 75 seconds with mild agitation
     - For DWL 66+ exposure allow up to 120 seconds with mild agitation
   - A single bath should be able to process 6 wafers
   - *Important*: Time may fluctuate with mask design, you will need to watch for your features to develop by eye and calibrate for different processes. 
   - Rinse in DI >3x times
   - Dispose of used developer in designated waste bottle in acid/base hood

9. Inspect
   - Check feature marks, alignment marks under microscope with yellow light filter
   - Check resist thickness, should be 14-15 microns