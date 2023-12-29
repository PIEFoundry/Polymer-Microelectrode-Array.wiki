This page documents the microlithography process used in standard PIE Foundry multi-project-wafer microfabrication runs. Current as of: 2024/12/28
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
   - Evaporate a 225 nm thick metal layer. 
   - Typical stack is Ti/Pt/Au/Pt; 20/25/155/25 nm; 
   - Ti/Pt at 1 angstroms/second
   - Au at 2 angstroms/second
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
</details>
<details><summary>
<H3> Parylene Etch #1</H3>
</summary>

13. Etch Mask
   - Prepare a photoresist etch mask, approx. 15 um thick, defining the outline of the MEA. [See Etch Mask Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/RIE-Etch-Mask-Lithography). 
14. DRIE Etch
   - Etch approx. 10 microns of Parylene C using O2 deep reactive ion etch. Etch depth should match first Parylene C layer thickness. 
     - **Two step switch-chemistry process**: Approx. 100 loops; Wafers etched in batches of 60 cycles or fewer, vented and cooled to room temperature between batches
     - **Etch Step**
        - **Gas**: 60 sccm O2, 40 sccm Ar
        - **RF Power**: 20 W
        - **ICP Power**: 700 W
        - **Time**: 10 seconds
     - **Passivation Step**
        - **Gas**: 35 sccm C4F8, 40 sccm Ar
        - **RF Power**: 10 W
        - **ICP Power**: 700 W
        - **Time**: 3 seconds
   - Current estimated etch rate: 0.1 micron/cycle
15. Strip Mask
   - Strip photoresist mask in sequential baths of acetone (2-5 minutes), isopropanol (2-5 minutes), and rinse 3x in DI water. 
   - Blow dry with nitrogen
16. Dry Bake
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

17. Etch Mask
   - Prepare a photoresist etch mask, approx. 15 um thick, defining the outline of the MEA, and the openings over the electrodes and contact pads. [See Etch Mask Protocol](https://github.com/PIEFoundry/Microfabrication/wiki/RIE-Etch-Mask-Lithography). 
18. RIE Etch
   - Etch approx. 10 microns of Parylene C using O2 deep reactive ion etch. Etch depth should match first Parylene C layer thickness. 
     - **Two step switch-chemistry process**: Approx. 100 loops; Wafers etched in batches of 60 cycles or fewer, vented and cooled to room temperature between batches
     - **Etch Step**
        - **Gas**: 60 sccm O2, 40 sccm Ar
        - **RF Power**: 20 W
        - **ICP Power**: 700 W
        - **Time**: 10 seconds
     - **Passivation Step**
        - **Gas**: 35 sccm C4F8, 40 sccm Ar
        - **RF Power**: 10 W
        - **ICP Power**: 700 W
        - **Time**: 3 seconds
   - Current estimated etch rate: 0.1 micron/cycle
19. Strip Mask
   - Strip photoresist mask in sequential baths of acetone (2-5 minutes), isopropanol (2-5 minutes), soak in DI water
20. Release MEAs
   - Slowly release MEAs off wafer while submerged in deionized water. Avoid tugging or directly pulling on MEAs directly. Use fine tweezer or needle to separate Parylene C from wafer in region away from electrodes and contacts. Allow water to flow in underneath polymer

</details>
<details><summary>
<H3>Post-Processing</H3>
</summary>

21. Thermal Anneal
   - Vacuum anneal MEAs sandwiched between alumina ceramic plates.
   - Purge oven 3x with nitrogen prior to starting program
     - **Time**: 48 hour soak; 8 hour ramp up; 8 hour ramp down
     - **Temperature**: 200 C; 
     - **Pressure**: Full vacuum
     - **Tool**: Cascade Tek
22. High-Temperature Anneal
   - Vacuum anneal MEAs sandwiched between alumina ceramic plates.
     - **Time**: 3 hour soak; 2 hour ramp up; cool down under vacuum
     - **Temperature**: 275C; 
     - **Pressure**: Full vacuum
23. Oxygen Plasma
   - Attach MEAs to carrier wafer (Si or glass) face-up, using small bits of kapton tape. 
     - **Time**: 300 seconds
     - **Temperature**: Room temperature
     - **Pressure**: 125 mTorr
     - **Power**: 100 W
     - **Flow**: 30 SCCM O2
     - **Tool**: YES Asher
</details>

<details><summary>
<H3>Underfill & OVerfill</H3>
</summary>

</details>