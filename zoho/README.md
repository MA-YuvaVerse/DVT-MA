# Zoho CRM automations (DVT CRM sandbox)

Source of the Deluge functions deployed in Zoho, kept here as a backup.

| Function | Workflow (trigger) | What it does |
|---|---|---|
| `proposal_automation` | Proposals (Deals): create or edit | Proposal ID (YY + 5 digits). One Scope/Version record per scope row, named `ProposalID.n` and linked through the row's **Version ID** lookup; row edits are copied to the version (only changed fields, never duplicates). Open > 45 days sets Probability to 15%. On **DVT Won**: Final Proposal Value = sum of Selected versions, and one Project per Selected version (`YYMM18##` + P/D/M/S/O, add-ons `parent-n`) with **Proposal Version**, vendors and costs. Estimated Proposal Value stays manual. |
| `sync_vendor_quotes` | Scope/Versions: create or edit | Version number + two-way sync with its proposal scope row (a version created on its own gets a new row). Acquisition and Mapping quote rows create/update Vendor Quotes (type Acquisition / Mapping), keyed by the row's Acq/Map Quote ID lookup. Mapping Cost/Acre = vendor cost / version Mapping Acres. Selected costs rolled up to the version. |
| `vendor_quote_automation` | Vendor Quotes: create or edit | Edits on a Vendor Quote update its quote row; a Vendor Quote created on its own adds and links a new row (no duplicates). |

Status mapping between the scope table (Version Status) and the version record (Status): DVT Won ↔ Selected, Cancelled / Client Lost / Client Won-DVT Lost → Cancelled, Abandoned ↔ Abandoned, everything else → Open.

## Cost rules (Nov 24, per the 11-11 sheet)
- Total = Proposal Version Cost (`Proposal_Cost`, typed) when filled, else Value (the scope row's Proposal Total).
- Contribution Margin (Scope_Versions) = `If(IsEmpty(${Proposal_Cost}),${Value},${Proposal_Cost})-(${Total_Vendor_Costs}+${Select_Mapping_Cost})`
- Contribution Margin % = `If(T>0,(T-(${Total_Vendor_Costs}+${Select_Mapping_Cost}))/T*100,0)`, T = the same If(IsEmpty(...)) total.
  (`IsEmpty` is needed: an empty Proposal_Cost does not fall back to Value otherwise. A formula cannot use another
  formula field, and expressions are limited to 255 characters.)
- Selected acquisition / mapping costs are rolled up by `sync_vendor_quotes`. No Proposal Version Cost total and no
  Internal Cost (field deleted); Proposal_Cost is typed by the user (no automation).
- Final Proposal Value (Deals) = sum of the Selected versions' Value (set at DVT Won by `proposal_automation`).
- Open > 45 days -> 15%: the daily schedule counts from Proposal Request Date (else Created Time).

## Dashboard "DroneView Home" (analytics 7550436000001382001)
KPIs: Open proposals, Pipeline (Amount), Weighted (Expected Revenue), Open over 45 days (Open + 15%),
Projects in progress, Backlog, To be billed. Panels: Open over 45 days list, Open proposals by status,
Invoicing, Mapping due from the sub, Projects by status, Vendor quotes expiring (new Vendor Quotes field Quote_Expiry_Date).
Follow-ups due waits on a Next Follow-up date field (API rejects relative-date filters).

## Live (production org 7638879000000020005), Nov 24
Deployed from the sandbox, then fixed/completed here:
- Subform Proposal Services/Scope: added `P_Version` (Version ID lookup) and `Version_Status` (Open/Selected/Not Selected/Cancelled/Abandoned) - the sandbox change set for the subform was not deployed.
- Margin formulas re-applied (the deploy carried an older version) with the IsEmpty fix.
- Dashboard "DroneView Home" recreated (analytics 7638879000001151001).
- Existing data: Proposal_ID set from the proposal names (2500472, 2600366, 2500158, 2600380, 2600371); versions renamed
  ProposalID.1 / created where missing, set Selected and linked to their rows and existing projects.
- IDs backfilled (workbook IDs where matched): 15 companies, 8 contacts, 11 sensors, 1 location.
- Live test passed end to end (proposal ID, versions, quotes AQ/MQ, cost roll-up, margin, quote edit sync, DVT Won -> project, ID rule); test records deleted.
- Aligned with the sandbox: BPC = MV0001, Kucera = "C0110, AV0025", contacts Ubasineke PM/CPM00409, Betts PM/CPM00410.
  Legacy Contacts rule "Update PM ID, Display Name" left as in the sandbox (untouched).
- Contacts (live): Project Manager ID and Client PM ID are set on creation only and are unique. "Contact Unique ID" rule runs on
  create only; the old "Update Client PM ID" field update was removed from "Update PM ID, Display Name" (display name and
  contact status steps kept) and its definition deleted. Duplicate Jay Tinsman (no company) deleted; empty US Silica scope row removed.
  Same Contacts change still to be made in the sandbox.

## Dec 10 – production fixes for the sandbox → production subform deploy conflicts

Cause: the sandbox relabelled the old unused quote-row fields "Old …" and gave the new fields the same labels
("Quote Status"), so production saw duplicate names; the $/Flight Acre formula needed Flight_Acres, which was not in production;
the scope-row removals were blocked because production's Proposal Acre formula used Project_Acres.
Done in production (DVT CRM):
- Acquisition_Vendor_Quotes: old Quote_Date / Quote_Status relabelled "Old Quote Date" / "Old Quote Status"; created Flight_Acres,
  GSD_cm, LiDAR_PPSM, Acq_Quote_Date (Quote Date Received), Acq_Quote_Status (Quote Status), Sensor_Technology,
  Cost_per_Flight_Acre ($/Flight Acre). A first try of the formula got API name Flight_Acre; it is relabelled
  "ZZ Delete Flight Acre" (empty, to delete in Setup; the API cannot delete fields).
- Mapping_Quotes: old Quote_Date / Quote_Status / Map_Quote_Date relabelled "Old …"; Est_Project_Days → Turnaround Days,
  Cost_Acre1 → $/Acre; created Mapping_Quote_Date, Map_Quote_Status, Cost_per_Linear_Mile.
- Proposal_Services_Scope: Proposal_Acre formula now Proposal_Total / Mapping_Acres. Project_Acres copied to Mapping_Acres on
  the 5 won deals' rows and versions; Project_Deliverables copied to the versions' Proposal_Deliverables (workflows off).
  Project_Type values (Volume Calcs, Topo 40/1, Solar, Sewer, Topo 40/1) have no new field and go when the field is deleted.

## Dec 9 – subform / quote fields aligned to the PV2 widget (sandbox mirrordevenv)

**Proposal Services/Scope row (Deals subform, one row = one Scope/Version)** – mirrors the version (version is master):
P_Version (Version ID), Proposal_Title, Proposal_Total, Proposal_Acre ($/Acre, formula Total/Mapping Acres),
Mapping_Acres, Linear_Miles, Linear_Width_ft, Cost_per_Linear_Mile ($/Linear Mile, formula Total/Linear Miles),
Proposal_Deliverables, Acquisition_Platform, Sensor_Technology (multi-select), Version_Status, Date_of_Proposal
(Version Request Date), Due_Date, Proposal_Sent_Date, Acq_Cost, Mapping_Cost, Contribution_Margin, CM_Percent (CM %),
Acquisition_Vendor, Mapping_Vendor (selected vendors' names), DVT_Project_Number.
Removed: Project_Type, Project_Deliverables, Flight_Acres, GSD, LiDAR_PPSM, Project_Acres, Data_Acq, Is_Linear.
Type (old Sensor Type) still to be removed in the layout editor (mandatory in the layout, API refuses).

**Scope_Versions** new: Acquisition_Vendor, Mapping_Vendor, DVT_Project_Number (text, set by sync_vendor_quotes /
proposal_automation), Cost_per_Acre ($/Acre) and Cost_per_Linear_Mile ($/Linear Mile) formulas.

**Acquisition_Vendor_Quotes rows** new: GSD_cm, LiDAR_PPSM, Flight_Acres, Sensor_Technology, Acq_Quote_Date
(Quote Date Received), Acq_Quote_Status (Quote Status), Cost_per_Flight_Acre ($/Flight Acre formula).
**Mapping_Quotes rows** new: Mapping_Quote_Date (Quote Date Received), Map_Quote_Status (Quote Status),
Cost_per_Linear_Mile ($/Linear Mile, set by sync); relabelled Est_Project_Days → Turnaround Days, Cost_Acre1 → $/Acre.
Old unused Quote_Date / Quote_Status / Map_Quote_Date relabelled "Old …".
**Vendor_Quotes** new: Linear_Miles (from the version), Cost_per_Flight_Acre, Cost_per_Linear_Mile formulas;
relabelled Est_Project_Days → Turnaround Days, Cost_per_Acre → $/Acre. The quote is master of its own values and
copies them (incl. status/date/GSD/PPSM/flight acres/sensor tech) to its row.

**Project**: Version_ID text field deleted; Proposal_Version lookup only (automation + PV2 widget PROJ_FIELDS updated).

## Dec 10 – dropdown options always come from Zoho (widget)
Every dropdown in the DV Proposals widget reads its options from Zoho's field settings: on every open, and again at most
once a minute while the screen stays open (`OPT_MODULES` in widget.html: Scope_Versions, Vendor_Quotes, Deals, Project,
Google_Drive_Documents). Adding, renaming, reordering or removing an option in Zoho Setup needs no new zip. The widget
holds no option lists of its own (the Drive Destination Folder fallback list was removed). Lists such as CLOSED / LOST /
OPEN_VER in widget.html are business rules (which statuses count as closed, lost, open), not dropdown options.
