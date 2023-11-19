## Goal
This charter hopes to define the design intent of the MEMS application alpha release. The following statements are meant to guide development and planning:  

* Users shall have the ability to view a basic dashboard overviewing medical inventory and institute statistics.  
* Users shall have the ability to create medical assets records. 
* Users shall have the ability to add new vendors, manufacturers, models and locations to assign them to medical assets.  
* Users shall have the ability to view and edit records within the institutes inventory.  

## Requirements and Specifications 
Indexing the charter vision, the requirements and specification for Release Alpha can be found here - [Link](https://1drv.ms/w/s!AIyt_5MLLrQsi6hh)

## Visual Designs 
All the visual designs for Release Alpha can be found here - [link](https://www.figma.com/file/3RZaloPTGo1Qe8rCp5Vv55/MEMS-UI-Design?node-id=0%3A1)

## Release Milestones

* Version 0.3
  * New integrated vendor form
    * Manufacturer Information Section - Ability to Select Manufacturer ✓
    * Manufacturer Information Section - Ability to Select Multiple Manufacturer
    * Manufacturer Information Section - Ability to Add New Manufacturer
    * Manufacturer Information Section - Ability to display Model Information after Manufacturer Selection ✓
    * Manufacturer Information Section - Ability to Add New Model
  * Revise PR #79
  * API Restart Bug Fix - Discovery
  * Process migrate from Reveal Foundation to MEMS
  * **Release: 06-AUG-2023**

* Version 0.4
  * New Asset Page
    * Align with Figma Design ✓
    * Integrate Geography API ✓
    * Integrate Vendor in Purchase Details ✓

  * Revised Dashboard Design
  * **Release: 09/17/23**

* Version 0.5
   * Revised Asset Page ✓
   * Align Asset Record with DB schema ✓
   * New fields New Model Record (Common Name and UMDNS Code) ✓
   * Department Field Integrated ✓
   * New Dashboard Design ✓
 * **Release: 10/08/23**

* Version 0.6
   * [IV] API for displaying unique models and metrics ✓
   * [EO] Integrate API for Asset List once Model is selected ✓
   * [EO] Integrate API for Asset Profile ✓
   * [EO] Asset Page - Fix - User should not be able to add a new model without selecting a manufacturer ✓
   * [AP] Meet with Martin and Bill to Revise the Poster at 5PM 16-OCT ✓
  * Relaunch on AWS
    * Reestablish Access to AWS
    * Process for launching on AWS
    * Ensure that all IDs are in an Object_ID format in the DB ✓
*  **Release: 10/29/23**

* Version 0.7
  * [MP] Advice on the direction for nomenclature integration 
  * [AZ] Align User Needs to Figma Design for the Alpha Release ✓
  * [AZ] Connect with Martin, Ed, and Bill to review the User Needs ✓
  * [ED] BugFix - User should have the ability to select a newly created Manufacturer and Model. ✓
  * [AP] Launching App on AWS
  * [ED] BugFix - Department and Facility integration
  * [AP] Conference readiness meeting w/ ED and AP 11/04/23 ✓
  * [PC] Introduction to Beta requirement strategy  ✓
  * [EP] Responsiveness of application on mobile ✓
*  **Release: 11/19/23**




* Version 0.X
  * Multiple Records created simultaneously
  * Common Folder for API and Client to access DB schema description
  * Minor Fix for Vendor Page 
  * Bug fix Vendor Form
  * Export assets from MEMS
  * Import Assets from Access DB
  * Introduce User Group Controls
  * Animation within Figma Prototype
  * **Release: 30-Jul-2023**

## Document Repository
* [Backend Architecture](https://1drv.ms/u/s!Aoyt_5MLLrQsi9Iw3Ktv4353Rs3axw?e=yBTxgI)
* [Sprints](https://1drv.ms/u/s!Aoyt_5MLLrQsi68wzI6AR0NmPgJlig?e=CUq1wy)
