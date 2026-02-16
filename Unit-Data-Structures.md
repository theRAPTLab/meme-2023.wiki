<< [[Units](https://github.com/theRAPTLab/meme-2023/wiki/Unit-Data-Structures/Units)](Units)

---

# Table of Contents

- [[Units Folder Structure](https://github.com/theRAPTLab/meme-2023/wiki/Unit-Data-Structures/_edit#units-folder-structure)](#units-folder-structure)
- [[Units YAML Data Structure](https://github.com/theRAPTLab/meme-2023/wiki/Unit-Data-Structures/_edit#units-yaml-data-structure)](#units-yaml-data-structure)

---

# Units Folder Structure

Units are defined as a folder. 

- You can have as many units as you want.
- Resources are stored in `resources` folders in each unit folder.
  - Add a `theme.png` image to override the default science background.
- MEME will happily gulp down every `*.yaml` file and combine them all together.

```
/units
  /wetlands            # folder name works as id
    wetlands.yaml 
    /resources
      theme.png        # image to display in left sidebar
      fish.pdf
      marsh.pdf
  /beavers
    beavers.yaml
    /resources
      beaver.pdf
      trees.pdf
      dam.pdf      
```

---


# Units YAML Data Structure

The basic unit yaml file consists of five objects: `label`, `resources`, `ratings`, `commentTypes`, and `preferences`.

`units/exampleUnit/example.yaml`

```yaml
label: 'Example Unit'
resources: [...]
ratings: [...]
commentTypes: [...] 
preferences: {...}
```

> [!TIP]
> Pro Tip
> Because the app will load all yaml files, you can split out the sections into separate files.
>
> e.g. 
>
> - `units/demo/baseunit.yaml` -- with main `label` and `ratings`
> - `units/demo/resources.yaml` -- with only the `resources` object
> - `units/demo/commentTypes.yaml` -- with only the `commentTypes` object
> - `units/demo/prefs.yaml` -- with only the `preferences` object -- note the name doesn't need to match`
>
> And then you can easily copy the files to other units.
> Use caution though because if you re-define one of the objects, they can clobber each other.

## `label`

`label` is a human readable name for the unit.  It appears on:

- Classroom Admin Panel list of of units
- Model Select View -- The active unit is displayed in the "Create New Model: xxxx Unit" button
- Model View -- The model's unit is displayed in the lower left

## `resources`

Resources are an array consisting of 5 items:

- `id` -- numeric id used for the footnote
- `label` -- human readable label for the evidence
- `notes` -- a short descriptive string displayed below the label in the library
- `type` -- determines the icon displayed, e.g. `idea`
- `url` -- A filename reference or a URL.

Valid `types` (see `EVResourceTypeIcon.jsx`)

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

## `ratings`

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

## `commentTypes`

Comment Types are arrays with 3 items:

- `slug` -- a comment type id
- `label` -- human readable label for the comment type -- this is displayed in the comment type selector dropdown
- `prompts` -- an array of prompts that define one or more questions with either text answers or dropdown menu answers.

**Prompt Formats** are:

- `text` -- data is stored as a single string

- `dropdown` (menu) -- single-select, single-view

- `checkbox` (multi-select) -- multi-select, multi-view
  data is stored as a single delimited (\n) string so that it is human readable
   The format is '<optionLabel>\n', e.g.

   ```
  Apples\n
  Banana\n
  Orange
   ```

- `radio` (scale) -- single-select, multi vertical view

- `likert` -- single-select, multi horizontal view

- `discrete-slider` -- single-select, stacked horizontal view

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



## `preferences`

Preferences is a simple object.  Currently there are two values:

* `entityLabelWordLimit` -- sets the number of words that are allowed in a property (entity or outcome) before you get a warning about the length [[#141](https://github.com/theRAPTLab/meme-2023/issues/141)](https://github.com/theRAPTLab/meme-2023/issues/141)
* `entityLabelWordLimitWarning` -- the warning message displayed if the user exceeds the limit

For example:

```
preferences:
  entityLabelWordLimit: 5
  entityLabelWordLimitWarning: 'This seems like a lot of information, would it be clearer if you split this into multiple entities, outcomes and processes?'
```