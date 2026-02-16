## Units Overview

To make it easier to define and manage projects for pilot studies, we've introduced the notion of a "Unit".  A Unit defines:
* Label -- e.g. "Wetlands Unit"
* Resources -- Sources for the Evidence Library, including files like PDFs
* Ratings -- e.g. "agree", "disagree"
* Comment Types -- e.g. "Comment", "Need Evidence"
* Preferences -- e.g. `theme.png`, `entityLabelWordLimit`

Units are defined purely via files and folders.  This should make things very portable and easy to clone, backup, and manage.
* Units are defined in relation to a classroom.  
   * Each Classroom has a "active" unit that is selected ONLY when a student creates a new model.
   * Once a model has been created, changing the classroom's "active" unit will not affect existing models
   * The general expected worfklow is: a) teacher sets up a classroom and selects a unit, b) students create models using that unit, when the unit is over, c) teacher selects a different unit for the classroom, and d) when students create a new model, it will be created with the newly selected unit
* When creating a new model, the current unit is displayed in the "Create New Model" button
* The current unit name is displayed in the lower left of the Panel Tools.
<img width="336" height="102" alt="screenshot_366" src="https://github.com/user-attachments/assets/816adde4-a3c5-475c-8537-bab271055630" />



# Sections

- [Unit Data Structures](unit-data-structures)
- [Using Units](using-units)

---

See #60 and #51 #52 #104