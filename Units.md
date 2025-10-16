Addresses #60 and #51 #52 #104

## Units Overview

To make it easier to define and manage projects for pilot studies, we've introduced the notion of a "Unit".  A Unit defines:
* Label -- e.g. "Wetlands Unit"
* Resources -- Sources for the Evidence Library, including files like PDFs
* Ratings -- e.g. "agree", "disagree"
* Comment Types -- e.g. "Comment", "Need Evidence"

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

## Units Folder Structure

Units are defined as a folder. 
- You can have as many units as you want.
- Resources are stored in `resources` folders in each unit folder
- MEME will happily gulp down every `*.yaml` file and combine them all together.

```
/units
  /wetlands            # folder name works as id
    wetlands.yaml 
    /resources
      fish.pdf
      marsh.pdf
  /beavers
    beavers.yaml
    /resources
      beaver.pdf
      trees.pdf
      dam.pdf      
```

## Units YAML Data Structure

The basic unit yaml file consists of four objects: `label`, `resources`, `ratings`, and `commentTypes`.

`units/exampleUnit/example.yaml`
```yaml
label: 'Example Unit'
resources: [...]
ratings: [...]
commentTypes: [...] 
```

> [!TIP]
> Pro Tip
> Because the app will load all yaml files, you can split out the sections into separate files.
>
> e.g. 
> - `units/demo/baseunit.yaml` -- with main `label` and `ratings`
> - `units/demo/resources.yaml` -- with only the `resources` object
> - `units/demo/commentTypes.yaml` -- with only the `commentTypes` object
>
> And then you can easily copy the files to other units.
> Use caution though because if you re-define one of the objects, they can clobber each other.


#### `resources`
Resources are an array consisting of 5 items:
- `id` -- numeric id used for the footnote
- `label` -- human readable label for the evidence
- `notes` -- a short descriptive string displayed below the label in the library
- `type` -- determines the icon displayed, e.g. `idea`
- `url` -- A filename reference or a URL.

Valid `types`
```
const RESOURCE_TYPES = {
  simulation: ImageIcon,
  assumption: IdeaIcon,
  idea: IdeaIcon,
  report: DescriptionIcon,
  question: ContactSupportIcon,
  other: DescriptionIcon
};
```


Note on use:
- The `id` is used as the footnote reference.
- The order of items in the Evidence Library is determined by the order of the items in the unit definition.

e.g. "Fish" will appear first in the Evidence Library because it's the first item in the array.  When you create an evidence link for "Fish" it will use `2a` because the `id` is 2.
```yaml
resources:
  - id: 2
    label: 'Fish'
    notes: 'Aquatic creatures.'
    type: 'pdf'
    url: 'Resource 1_Habits of the New Fish.pdf'
  - id: 1
    label: 'Algae'
    notes: 'Food source.'
    type: 'pdf'
    url: 'Resource 5_Water Quality Report.pdf'
```

#### `ratings`
Ratings are an array of 3 items:
- `label` -- human readable label for the rating
- `rating` -- a numeric value, generally from positive to negative
- `svgdefKey` -- this points to the SVG icon

`svgdefKey` values:
- `ratingsAgreeStrongly`
- `ratingsAgree`
- `ratingsNone`
- `ratingsDisagree`
- `ratingsDisagreeStrongly`

```yaml
ratings:
  - label: 'Algae Agrees'
    rating: 1
    svgdefKey: 'ratingsAgree'
  - label: 'Algae None'
    rating: 0
    svgdefKey: 'ratingsNone'
  - label: 'Algae Disagrees'
    rating: -1
    svgdefKey: 'ratingsDisagree'
```

#### `commentTypes`
Comment Types are arrays with 3 items:
- `slug` -- a comment type id
- `label` -- human readable label for the comment type -- this is displayed in the comment type selector dropdown
- `prompts` -- an array of prompts that define one or more questions with either text answers or dropdown menu answers.

You can find other example comment types in the `DEFAULT_CommentTypes` constant in `dc-comments.js`.  Just copy the same format, switching JSON to YAML.

```yaml
commentTypes:
  - slug: 'cmt'
    label: 'Comment'
    prompts:
      - format: 'text'
        prompt: 'Comment'
        help: 'Use this for any general comment.'
        feedback: ''
  - slug: 'evidence'
    label: 'Backed up by enough good evidence'
    prompts:
      - format: 'dropdown'
        prompt: 'Is this based on evidence and facts?'
        options:
          - 'Yes'
          - 'Some'
          - 'No'
        helpIgnore: 'Select one.'
      - format: 'text'
        prompt: 'What would you change?'
        help: "Please list specific evidence or facts, and how you'd change the model."
        feedback: ''
```




## To Add a Unit

> [!IMPORTANT]
> Always **test units** before adding them to a production server.  In general you should:
> 1. Update the unit defintion
> 2. Run `npm run dev` on a local dev machine
> 3. Review the terminal log -- if there are any validation errors, they will appear as red error messages.
> 4. Fix the validation errors
> 5. Run `npm run dev` until you clear the error
> 6. Only then should you upload to a production server.

Add units by simply adding new unit definitions and folders to the `/units/` folder.

1. Add a `<repodir>/units` folder if one doesn't already exist
2. Add a folder for the unit, e.g. `/units/wetlands`

> [!IMPORTANT]
> Keep unit folder names short with no spaces.
> The unit folder name can contain letters, numbers, underscore _, and hyphen - 

3. Add a resources folder for the unit, e.g. `units/wetlands/resources`
4. Create a `YAML` file -- it's probably easiest to copy an existing YAML file.
   The name of the yaml file actually doesn't matter.  In fact you can add multiple YAML files and they'd all load.
5. Update Label, Resources, Ratings, and CommentTypes.

> [!IMPORTANT]
> Always review terminal messages when starting the server!  
> Watch out especially for validation errors!
> If an expected Unit is missing, most likely it's because of a validation error.

6. Restart the server to load the new units
7. If you have existing Classrooms, you'll want to review the current active unit for each classroom.



## Using Units

> [!WARNING]
> Changing or **removing** unit definitions (e.g. `resources` or `commentTypes`) for existing models can
> lead to data corruption or errors or odd behaviors.  **Avoid removing existing unit information on live models!!**

A few key points:
- Units are loaded when the MEME app is started (e.g. via `npm start` or `npm run dev`).
- Currently changes to units while the server is running are not detected, so if you **make changes**, you will need to **restart the server**.
- Units are determined by a `unitId` variable that is stored with the model.  The `unitId` is the folder name.

> [!CAUTION]
> Don't arbitrarily change the unit folder name!  This might detach the model from the unit!

### Validation
The unit yaml files will do basic validation when the app loads, checking:
- Required fields are present
- Field types (string, integer, etc)
- Valid folder names (no spaces, letters, numbers, underscore, and hyphen only)

### Changing Units

You can add, modify, or remove units with some caveats, see below.  Use the Classroom Panel's "Reload Units" button to force the server to reload the unit definitions.  (You don't have to restart the server).

> [!IMPORTANT]
> Always **test units** after making any changes and fix any validation issues before adding them to a production server.  

You can safely **add** units by:
1. Define and upload your unit definitions and resources to the server
2. Open the Admin interface and in the Classrooms panel, click "Reload Units".
This will cause the server to re-read the unit definitions from disk and 

It is relatively safe to **modify** exiting unit parameters, especially things like labels:
- `label`
- resources: `label`, `notes`, `type`, `url`
- ratings: `label`, `rating`, `svgdefKey`
- commentTypes: `label`

But be VERY careful with changing ids (or `slug`).  Changing these values can lead to unexpected behavior.
- resources: Changing the `id` can lead to issues for existing models if evidence has already been linked to a resource.
- commentTypes: Adding or removing prompts for an existing comment type should be gracefully handled.  Data is preserved and shouldn't result in an error.  Though some prompts may be mapped to different prompts.

AND, be very careful **removing** any unit definition!!  It is generally not recommended and can lead to issues for any models that already make use of a feature.  The app should mostly gracefully fall back to resources that are not found, but the app will display error messages or fail silently.  There is no migration code.
- resources: Removing a resource can lead to errors if an evidence link has already been created.
- commentType: Removing a commentType should be handled gracefully, but the comment will have a "not found"n error displayed.
- ratings: Removing a rating can lead to unexpected behavior.

Adding a resource to an existing unit can work, but if the student model is open, you may have to reload the model to add new evidence links.

## Issues

> [!WARNING]
> Existing models that predate Units might be a problem.  You're best off creating a new model and immediately selecting a unit.
