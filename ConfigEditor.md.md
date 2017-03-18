# Feature Configuration Editor

Feature configuration editor allows to create feature configuration according to
the specified feature model. See [feauture model editor](ModelEditor.md) how
to create a feauture model.

## Feature Modeling Perspective

It is recommended to switch to *Feature Modeling Perspective* which is available
from *Menu > Window > Open Perspective > Other*. This perspective provides
collection of standard views and their layout.

## Creating New Feature Configuration

1. Open *New Feature Configuration Wizard* from *Menu > File > Other..* by
   selecting *YAFMT > New Feature Configuration*.
2. Select parent project and name of the feature configuration file.
   Click *Next* to continue.
3. Choose appropriate feature model and set properties of the feature
   configuration. Click *Finish* to complete the wizard.

**Note:** You can also open the wizard via context menu of a selected
feature model file inside the *projects* view. In that case, the selected
feature model is used as default for the new feature configuration.

![New feature model wizard, page 1](img/fc-wizard-1.png)
![New feature model wizard, page 2](img/fc-wizard-2.png)


## The Editor Interface

The editor interface consists of 2 parts:

1. [Editing area](#markdown-header-editing-area).
2. [Settings panel](#markdown-header-settings-panel).

![Feature Configuration Editor 1](img/fc-editor-1.png)

## Using the Editor

### Editing Area

* Double-click on a feature to add or remove it from the configuration.
* Double-click on an attribute to edit its value.
* Features can be also added or removed using toolbar or context menu.
* Properties of selected objects can be edited in the [properties view](ModelEditor.md#markdown-header-properties-view).
* The configuration tree grows (or is pruned) as you select more and more features.

#### Toolbar and Context Menu Actions

 Icon                          |    Name                       | Keyboard shortcut | Description
-------------------------------|-------------------------------|-------------------|-----------------------------------
![](img/icon-zoom-in.gif)      | Zoom In                       | *Ctrl++*          | Zooms in. You can also use mouse wheel together with *Ctrl* to zoom.
![](img/icon-zoom-out.gif)     | Zoom Out                      | *Ctrl+-*          | Zooms out. You can also use mouse wheel together with *Ctrl* to zoom.
                               | Select All                    | *Ctrl+A*          | Selects all objects.
![](img/icon-undo.gif)         | Undo                          | *Ctrl+Z*          | Undoes the last action.
![](img/icon-redo.gif)         | Redo                          | *Shift+Ctrl+Z*    | Re-does the last undone action.
![](img/icon-select.png)       | Select Features               | *Ctrl+S*          | Adds feature to the configuration.
![](img/icon-deselect.png)     | Deselect Features             | *Ctrl+D*          | Removes feature from the configuration.
![](img/icon-visualizer.png)   | Show Feature Model Visualizer |                   | Opens [feature model visualizer](Visualizer.md) view.
                               | Export as Image               |                   | Opens dialog window to export contents of the editing area as an image.

#### Editor objects

 Object Visuals                     | Description
------------------------------------|-----------------------------------------------
![](img/unselected-feature.png)     | Unselected feature. This feature is not present in the configuration, but can be added.
![](img/selected-feature.png)       | Selected feature. This feature is part of the configuration.
![](img/selected-feature-error.png) | Selected feature with validation error. The tooltip of the ![Error](img/icon-error.png) icon contains error message. Validation errors are also displayed in the [problems view](ModelEditor.md#markdown-header-problems-view).
![](img/unselectable-feature.png)   | Unselectable feature. This feature cannot be added to the configuration due to a constraint (defined by a feature group).

### Settings Panel

* Use the *Layout* combo box to change layout of the displayed tree.
    * The *vertical tree layout* is shown on [the image above](#markdown-header-the-editor-interface).
    * The images below show the *horizontal tree layout*.
* Use the *Unselected features visibility* combo box to change visibility of
  features available to add to the configuration.
    * *Hide All* item hides all options (useful when printing diagram).
    * *Show Only Selectable* item shows only valid options (according to constraints defined by feature groups).
    * *Show All* item shows everything.

![Feature Configuration Editor 2](img/fc-editor-2.png)
![Feature Configuration Editor 3](img/fc-editor-3.png)
![Feature Configuration Editor 4](img/fc-editor-4.png)

## Views

See [feauture model editor](ModelEditor.md#markdown-header-views) page for more
information about available views.
