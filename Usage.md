## Instructions

### 1 Opening the macro browser

Edit or create the page, where you want to use STEP BY STEP. In the editor, click on Insert more content and then on Other macros.

![grafik](https://user-images.githubusercontent.com/12909076/227207100-a2d8a7c5-0405-4938-ba75-14a7f5d0413b.png)


### 2 Selecting the Wrapper macro

In the newly opened Dialog type STEP BY STEP into the search field. Click onto the macro STEP BY STEP: Wrapper.

![grafik](https://user-images.githubusercontent.com/12909076/227207347-7d21aad7-f569-4493-8518-6b00f830f12f.png)


### 3 Configuring the wrapper macro

On the left you can configure the macro according to your needs. All parameters and their meaning / usage can be found in section Macro Parameters.

With the Preview you can test the individual parameters, as soon as we have added individual steps, you will be able to see the actual content in this preview.

Afterwards click Insert.

![grafik](https://user-images.githubusercontent.com/12909076/227207582-b40a6229-7b62-402a-9f96-334b2a4c9070.png)


### 4 Adding steps

Each step (also a macro) has to be placed inside the body of the Wrapper macro. Click into the Wrapper macro and insert the STEP BY STEP: Step macro inside the Wrappers body via the macro browser like we did in previous steps.


### 5 Configuring the step

A macro configuration dialog will be opened, where you can configure the title and short description of the step. These values will be shown in the header bar of the STEP BY STEP guide. Details on the parameters can be found in section Macro Parameters.

The preview in this macro won't show the end result, but only a note.

Afterwards click Insert.

![grafik](https://user-images.githubusercontent.com/12909076/227208457-d234f790-3aaf-44ef-87e0-230d0fa9b5d4.png)


### 6 Adding content to the step

Now inside the Step macro body, you can add content to your liking. Afterwards repeat steps 4 till 6 for each step you need. You can always edit the Wrapper macro in order to see a preview of the result. Note, that since this app is responsive, the preview might differ a little bit from the end result.

![grafik](https://user-images.githubusercontent.com/12909076/227208608-dd4465b1-0f76-40f6-a991-763eb4f7237e.png)


### 7 The result

After saving the content, the step by step guide will be ready to use.

![grafik](https://user-images.githubusercontent.com/12909076/227208852-24f4b6a6-0450-4b45-875c-8b478169bf3b.png)



***






## Macro Parameters

### STEP BY STEP: Wrapper

Parameter (en) | Parameter (de) | Required | Description
-- | -- | -- | --
All Steps clickable from the start | Alle Schritte anklickbar von Beginn an |   | If unchecked, a user has to view a step first via the "next" button, in order to activate it. Afterwards a user can revisit active steps also via the top bar.If checked, a user can navigate via the top bar between all steps in an arbitrary manner.
Theme | Theme | X | Different styles for the STEP BY STEP Guide.
Transition effect | Transition Effekt | X | When switching between steps, a transition effect can be defined.
Buttons position | Buttons Position | X | The position of the "next" and "previous" buttons.
Custom text "next" button | Text "Weiter" Button |   | A custom label for the "next" button.
Custom text "previous" button | Text "Zurück" Button |   | A custom label for the "previous" button.
Selected step: Highlight color | Ausgewählter Schritt: Highlight Farbe |   | A custom highlight color for the selected step can be defined. All valid CSS color values can be used, e.g. "red", "#f7931e", "rgb(220, 100, 50)", etc.If not set, the link color of your Confluence instance will be used.
Finished step: Highlight color | Angeschlossene Schritte: Highlight Farbe |   | A custom highlight color for finished steps can be defined. All valid CSS color values can be used, e.g. "red", "#f7931e", "rgb(220, 100, 50)", etc.If not set, the color will be derived from the Selected step: Highlight color.
Show the title of each step inside the step window. | Titel jedes Schritts im Schritt-Fenster anzeigen. |   | If checked, the title of the step (see next section) will be shown as a Heading 2 on each step.


### STEP BY STEP: Step

Parameter (en) | Parameter (de) | Required | Description
-- | -- | -- | --
Title of the individual Step | Titel des Schritts | X | The title of the step will be shown as the first line in the top bar.If the parameter "Show the title of each step inside the step window." of the Wrapper macro is checked, this title will also be shown on each step.
Short step description | Kurzbeschreibung des Schritts |   | A short additional description for the step can be provided.

