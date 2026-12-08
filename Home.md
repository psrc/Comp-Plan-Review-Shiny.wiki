Specification Notes

* The top of the main page should allow the user to choose a Plan Year, which will filter the plans and materials to only those that match that Plan Year.  

* Possibly add a "Plan" tab alongside "Materials", "Contacts", etc., which would expose the fields in the selected jurisdiction's plan for the selected Plan Year.


### Elements to implement from "Plan Review Tracker.xlsx"

* "Summary List" tab: these are reports or summaries that could be housed within the "Summaries" tab in the main tab set

* "Draft Plan Progress" tab: 
  * The PSRC Comments columns are a many-to-one relationship with tblPlan, and could exist in their own tab for a given jurisdiction-year.

* "Adoption + Certification" tab: These are plan-level attributes that might should exist as columns on the [dbo].[Plan] table