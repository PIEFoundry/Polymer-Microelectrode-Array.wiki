This page documents the typical microfabrication steps used to build most PIE Foundry Parylene C -based Microelectrode Arrays. Current as of: 2023/1/18
***
<details><summary>
<H3> Base Parylene C Layer</H3>
</summary>

1. Wafers
   - <100> Si wafer
   - 500 um thick
   - 100 mm diameter
   - Double-side-polished
2. Dry-bake 
   - Dry-bake the wafers in an oven at 110 C (or higher) for at least 15 minutes;
   - Or on a hotplate at similar temperature for at least 3 minutes. 
     - **Tool**: Cascade Tek or Lindberg Blue vacuum oven
3. Parylene C Deposition
   - Deposit a 10 micron thick layer of Parylene C on to wafers. [See Parylene C Deposition Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/Parylene-Chemical-Vapor-Deposition). 
4. Thermal Anneal
   - Vacuum anneal Parylene C coated wafers
     - **Time**: 4 hour
     - **Temperature**: 150 C
     - **Pressure**: Full vacuum
     - **Tool**: Cascade Tek oven
5. Oxygen Plasma
   - Expose wafers to oxygen plasma
     - **Time**: 300 seconds
     - **Temperature**: Room temperature
     - **Pressure**: 125 mTorr
     - **Power**: 100 W
     - **Flow**: 30 SCCM O2
     - **Tool**: YES Asher
</details>
<details><summary>
<H3>Electrode Layer</H3>
</summary>

6. Image Reversal Lithography
   - Prepare an image reversal photoresist mask of the electrodes, traces and contact pads. [See lithography protocol](https://github.com/PIEFoundry/Microfabrication/wiki/High-Resolution-Lift-Off-Lithography). 
   - Confirm thickness of photoresist with profilometer. Target is 1.1+- 0.1 micron. 
7. Oxygen Plasma
   - Expose wafers to oxygen plasma
     - **Time**: 300 seconds
     - **Temperature**: Room temperature
     - **Pressure**: 125 mTorr
     - **Power**: 100 W
     - **Flow**: 30 SCCM O2
     - **Tool**: YES Asher
8. Metal Deposition
   - Evaporate a 200 nm thick metal layer. 
   - Typical stack is Ti/Au/Pt; 20/155/25 nm at 2-3 angstroms/second
     - **Tool**: CHA Mark 50 Evaporator
9. Lift-Off
   - Lift-off excess metals to define pattern. [See lift-off protocol](https://github.com/PIEFoundry/Microfabrication/wiki/Metal-Lift-Off-on-Parylene-C).
</details>
<details><summary>
<H3>Insulation Parylene C Layer</H3>
</summary>
 
10. Oxygen Plasma
   - Expose wafers to oxygen plasma
     - **Time**: 300 seconds
     - **Temperature**: Room temperature
     - **Pressure**: 125 mTorr
     - **Power**: 100 W
     - **Flow**: 30 SCCM O2
     - **Tool**: YES Asher
11. Silanization
   - Silanize Pt surface of metal layer prior to insulation coating. [See A-174 Silanization Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/A-174-Adhesion-Promotor-Treatment). 
12. Parylene C Deposition
   - Deposit a 10 micron thick layer of Parylene C on to wafers. [See Parylene C Deposition Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/Parylene-Chemical-Vapor-Deposition). 
13. Thermal anneal
   - Vacuum anneal Parylene C coated wafers
     - **Time**: 4 hour
     - **Temperature**: 150 C
     - **Pressure**: Full vacuum
     - **Tool**: Cascade Tek oven
</details>
<details><summary>
<H3> Parylene Etch #1</H3>
</summary>

14. Etch Mask
   - Prepare a photoresist etch mask, approx. 15 um thick, defining the outline of the MEA. [See Etch Mask Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/RIE-Etch-Mask-Lithography). 
15. RIE Etch
   - Etch approx. 10 microns of Parylene C using O2 RIE. Etch depth should match first Parylene C layer thickness. 
     - **Time**: Approx. 60 minutes 
     - **Temperature**: Room temperature
     - **Pressure**: 150 mTorr
     - **Power**: 150 W
     - **Flow**: 50 SCCM O2
     - **Tool**: Oxford RIE 80
   - Current estimated etch rate: 0.185 micron/minute (1 wafer); 0.165 micron/minute (2 wafer)
16. Strip Mask
   - Strip photoresist mask in sequential baths of acetone (2-5 minutes), isopropanol (2-5 minutes), and rinse 3x in DI water. 
   - Blow dry with nitrogen
17. Dry Bake
   - Dry bake wafers under partial vacuum and nitrogen flow
     - **Time**: > 15 minutes
     - **Temperature**: 60 C
     - **Pressure**: 15" Hg
     - **Flow**: 15 SCCM nitrogen
     - **Tool**: Cascade Tek or Lindberg Blue vacuum oven
</details>
<details><summary>
<H3> Parylene Etch #2</H3>
</summary>

18. Etch Mask
   - Prepare a photoresist etch mask, approx. 15 um thick, defining the outline of the MEA, and the openings over the electrodes and contact pads. [See Etch Mask Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/RIE-Etch-Mask-Lithography). 
19. RIE Etch
   - Etch approx. 10 microns of Parylene C using O2 RIE. Etch depth should match second Parylene C layer thickness. 
     - **Time**: Approx. 60 minutes 
     - **Temperature**: Room temperature
     - **Pressure**: 150 mTorr
     - **Power**: 150 W
     - **Flow**: 50 SCCM O2
     - **Tool**: Oxford RIE 80
   - Current estimated etch rate: 0.185 micron/minute (1 wafer); 0.165 micron/minute (2 wafer)
20. Strip Mask
   - Strip photoresist mask in sequential baths of acetone (2-5 minutes), isopropanol (2-5 minutes), soak in DI water
21. Release MEAs
   - Slowly peel MEAs off wafer while submerged in water using tweezers. 

</details>
<details><summary>
<H3>Post-Processing</H3>
</summary>

22. Thermal Anneal
   - Vacuum anneal MEAs sandwiched between ceramic plates.
   - Purge oven 3x with nitrogen prior to starting program
     - **Time**: 48 hour; 8 hour ramp up; 8 hour ramp down
     - **Temperature**: 200 C; 
     - **Pressure**: Full vacuum
     - **Tool**: Cascade Tek
23. High-Temperature Anneal
   - Install Dataplate hotplate in Cascade Tek vacuum oven using rubber feedthrough and wire terminal block. 
   - Seal leaks around feedthrough using Parafilm.
   - Place devices sandwiched between ceramic plates on hotplate
     - Set temperature to 275 with 180 C per hour ramp
   - Pump down oven, then close vacuum and flood with nitrogen at 25-50 sccm
   - Ramp for 1.5 hour, then bake for additional 3 hours; Unplug hotplate and let cool below 90 C. 
     - **Time**: 3 hour bake; 1.5 hour ramp up; 1-2 hour cool down.
     - **Temperature**: 275 C; 
     - **Pressure**: Atmosphere
     - **Flow**: 25-30 SCCM nitrogen
     - **Tool**: Cascade Tek oven and Dataplate hotplate
24. Oxygen Plasma
   - Attach MEAs to carrier wafer (Si or glass) face-up, using small bits of kapton tape. 
     - **Time**: 300 seconds
     - **Temperature**: Room temperature
     - **Pressure**: 125 mTorr
     - **Power**: 100 W
     - **Flow**: 30 SCCM O2
     - **Tool**: YES Asher
</details>