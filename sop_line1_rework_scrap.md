# SOP: Logging Line 1 Rework vs. Scrap

**<ins>Version</ins>:** 1.2\
**<ins>Document ID</ins>:**  SOP-QA-L1-014\
**<ins>Applies to</ins>:** Line 1\
**<ins>Owner</ins>:** QA Lead | Review Cycle: Every 6 Months\
**<ins>Last reviewed</ins>:** Nov 29, 2026



## Purpose
Keep fixable rework separate from permanent scrap on Line 1 so daily scrap reports show real material waste instead of inflating scrap numbers.

## When to use it
Whenever a part on Line 1 fails dimensional or surface inspection.

## Safety First
- Wear standard shop-floor PPE (safety glasses and cut-resistant gloves where required around formed edges and bins)
- keep hands clear of moving press/diverter equipment.

## Steps for Line 1 QA Technicians
1.	Check each part coming off Line 1 using the standard gauge checklist (WI-QA-102).
2.	Place any failed part into the red bin at the QA bench so it does not get packed.
3.	Decide if the part can be fixed by re-forming or deburring:\
&nbsp;&nbsp;&nbsp;&nbsp;a. <ins>If fixable</ins>: Put a Yellow Tag on it and move it to the Rework Rack.\
&nbsp;&nbsp;&nbsp;&nbsp;b.	<ins>If not fixable</ins>: Put a Red Tag on it and drop it in the locked Scrap Bin.
5.	Open the QMS screen on the floor terminal (QMS Portal > Line 1 > Shift Log) and select your shift and part number.
6.	Enter fixable parts under code REWORK-REC with the unit count and defect reason.
7.	Enter permanent scrap parts under code SCRAP-PERM with the unit count and defect reason.
8.  Keep rework out of the permanent scrap bin and never combine the two counts in the QMS log.
9.	Count both bins 15 minutes before shift end, confirm the physical counts match the QMS log, and click Submit for Shift Lead sign-off.


## How you know it worked
Physical counts in the Rework Rack and locked Scrap Bin match the REWORK-REC and SCRAP-PERM totals on the submitted shift log, and daily Line 1 scrap reports reflect only SCRAP-PERM.

## Who to tell
Notify the Line 1 Shift Lead at shift handover, and flag any unusual spike or recurring defect reason to the QA Lead.
