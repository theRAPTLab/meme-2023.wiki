<< [[Units](https://github.com/theRAPTLab/meme-2023/wiki/Units)](Units)

---

# Table of Contents

- [[Add a Unit](https://github.com/theRAPTLab/meme-2023/wiki/add-a-unit)](add-a-unit)
- [[Using Units](https://github.com/theRAPTLab/meme-2023/wiki/using-units)](using-units)

---



Units are defined via folders and files in the root repo directory.



# Add a Unit

> [!IMPORTANT]
> **ALWAYS** **[[test units](https://github.com/theRAPTLab/meme-2023/wiki/using-units#validation-and-testing-units)](#validation-and-testing-units)** before adding them to a **production** server!!!

Add units by simply adding new unit definitions and folders to the `/units/` folder.

1. Add a `<repodir>/units` folder if one doesn't already exist
2. Add a folder for the unit, e.g. `/units/wetlands/`

> [!IMPORTANT]
> Keep unit folder names short with no spaces.
> The unit folder name can contain letters, numbers, underscore _, and hyphen - 

3. Add a resources folder for the unit, e.g. `units/wetlands/resources`
4. Add any resource files into the `resources` folder, e.g. pdfs, images, html pages, etc.
5. Create a `YAML` file -- it's probably easiest to copy an existing YAML file.
   The name of the yaml file actually doesn't matter.  In fact you can add multiple YAML files and they'd all load.
6. Update Label, Resources, Ratings, and CommentTypes definitions in the YAML file.  Refer to the [[Unit Data Structures](https://github.com/theRAPTLab/meme-2023/wiki/Unit-Data-Structures)](Unit-Data-Structures) page for more information.
7. Restart the server to load the new units

> [!IMPORTANT]
> Always review terminal messages when starting the server!  
> Watch out especially for validation errors!
> If an expected Unit is missing, most likely it's because of a validation error.

8. If you have existing Classrooms, you'll want to review the current active unit for each classroom, otherwise it will default to the first unit.


## Validation and Testing Units

The server will do basic validation of the yaml files when the app loads, checking:

- Required fields are present
- Field types (string, integer, etc)
- Valid folder names (no spaces, letters, numbers, underscore, and hyphen only)

In general, whenever you edit a unit, you should:

1. Run `npm run dev` on a local dev machine
2. Review the terminal log -- if there are any validation errors, they will appear as red error messages.
3. Fix the validation errors
4. Run `npm run dev` until you clear the error
5. Only then should you upload to a production server.


# Using Units

A few key points:

- Units are loaded when the MEME app is started (e.g. via `npm start` or `npm run dev`).
- Units are determined by a `unitId` variable that is stored with the model.  The `unitId` is the folder name.

> [!WARNING]
> Changing or **removing** unit definitions (e.g. `resources` or `commentTypes`) for existing models can
> lead to data corruption or errors or odd behaviors.  **Avoid removing existing unit information on live models!!**

> [!CAUTION]
> Don't arbitrarily change the unit folder name!  This might detach the model from the unit!


## Changing Units

You can add, modify, or remove units with some caveats, see below.  Use the Classroom Panel's "**Reload Units**" button to force the server to reload the unit definitions.  (You don't have to restart the server).

> [!IMPORTANT]
> Always **test units** after making any changes and fix any validation issues before adding them to a production server.  

You can safely **add** units by:

1. Define and upload your unit definitions and resources to the server
2. Open the Admin interface and in the Classrooms panel, click "**Reload Units**".
   This will cause the server to re-read the unit definitions from disk and 

It is relatively safe to **modify** exiting unit parameters, especially things like labels:

- `label`
- resources: `label`, `notes`, `type`, `url`
- ratings: `label`, `rating`, `svgdefKey`
- commentTypes: `label`

But be VERY careful with changing **ids** (or `slug`).  Changing these values can lead to unexpected behavior.

- resources: Changing the `id` can lead to issues for existing models if evidence has already been linked to a resource.
- commentTypes: Adding or removing prompts for an existing comment type should be gracefully handled.  Data is preserved and shouldn't result in an error.  Though some prompts may be mapped to different prompts.

AND, be very careful **removing** any unit definition!!  It is generally not recommended and can lead to issues for any models that already make use of a feature.  The app should mostly gracefully fall back to resources that are not found, but the app will display error messages or fail silently.  There is no migration code.

- resources: Removing a resource can lead to errors if an evidence link has already been created.
- commentType: Removing a commentType should be handled gracefully, but the comment will have a "not found"n error displayed.
- ratings: Removing a rating can lead to unexpected behavior.

Adding a resource to an existing unit can work, but if the student model is open, you may have to reload the model to add new evidence links.

## Known Issues

> [!WARNING]
> Existing models that predate Units (e.g. were created before Sept 2025 or used a tag prior to `IN_Spring_25_Comments_Fixed`) might be a problem.  It's safest to create a new model.