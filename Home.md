Specification Notes

* The top of the main page should allow the user to choose a Plan Year, which will filter the plans and materials to only those that match that Plan Year.  

* Possibly add a "Plan" tab alongside "Materials", "Contacts", etc., which would expose the fields in the selected jurisdiction's plan for the selected Plan Year.

* Users should be able to add multiple comments for each material, and also multiple comments for each plan. 



### Elements to implement from "Plan Review Tracker.xlsx"

* "Summary List" tab: these are reports or summaries that could be housed within the "Summaries" tab in the main tab set

* "Draft Plan Progress" tab: 
  * The PSRC Comments columns are a many-to-one relationship with tblPlan, and could exist in their own tab for a given jurisdiction-year.

* "Adoption + Certification" tab: These are plan-level attributes that might should exist as columns on the [dbo].[Plan] table

### Business Rules to be Mindful Of

* Some plans for a given batch year might be delayed/deferred.  These are still considered tied to the original batch/plan year even though they are reviewed and approved a year (or sometimes two) later.  This is why `PlanReviewYear` is independent of `[Year]` in the Plan table. 

* Amendments or revisions are sometimes submitted in relation to an already-approved plan.  PSRC's Boards to not typically act on or approve these changes, but we need to track these in the database.  These might be tracked as a new _material_ linked to the previously-approved plan. 

* One possible "material" document for a given plan could be the plan document itself.  