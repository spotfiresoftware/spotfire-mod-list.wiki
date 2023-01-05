This Mod for TIBCO Spotfire® can be used to display a selectable list of unique values in a column or a hierarchy.

<img src="https://community.tibco.com/servlet/rtaImage?eid=ka64z0000008RhU&feoid=00N4z000003259u&refid=0EM4z000003UmPC" alt="List Mod for TIBCO Spotfire®" width="520" height="325">

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-list/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-list/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-list) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

This visualization can display unique values in any categorical or hierarchical column.

# Configuration

A basic list can be configured by just selecting a single categorical column. If a hierarchy is used each level of the hierarchy will be indented. The depth of the hierarchy will also affect the styling:
* The first level will be displayed in bold if the hierarchy has two levels
* The first level will be displayed in uppercase and the second level will be bold if the hierarchy has three or more levels.

## Styling

The list will respond to changes in the canvas style. Label fonts, sizes and text color are determined by the visualization canvas styling settings.

# Usage

## Marking
* Clicking on an item will mark that item in the list and in all other visualizations that uses the same marking. You can mark several items by Ctrl-clicking on them.
* Clicking on a hierarchy header will mark all items underneath it.
* Clicking and dragging will mark a range of items in the list. You can mark several ranges by ctrl-clicking and dragging.

## Sorting
The list is sorted alphabetically in ascending order by default. Each branch in the hierarchy is sorted independently. To change the sort order, move the mouse over the list and click on the small gear icon to the left of the first item in the list.

Select a column to sort by in order to sort the list by a column in your dataset. E.g. if your data set looks like this you can display a list with the month in correct order by Sorting the list by the Order column:
| Order | Month     |
| ----- | --------- |
| 1     | January   |
| 2     | February  |
| 3     | March     |
| 4     | April     |
| 5     | May       |
| 6     | June      |
| 7     | July      |
| 8     | August    |
| 9     | September |
| 10    | October   |
| 11    | November  |
| 12    | December  |

Hierarchies are sorted hierarchically. The value of each node in the hierarchy is taken to be the sum of the values in all the leaves below it.

## Searching
Move the mouse over the list, click on the small gear icon to the left of the first item in the list and check the checkbox to make the search field visible. Start typing in the search box to filter the list.

The following subset of the Spotfire search syntax is supported:

* ab finds items that contains any word beginning with ab
* \*ab finds items that contains any word ending with ab
* \*ab\* finds items that contains any word with ab in the middle
* ab ba finds items that contains a word beginning with ab AND a word beginning with ba.
* "A Green Apple" finds items that containts the phrase A Green Apple
* Search is not case-sensitive.

## Scrolling
A scrollbar will appear when the mouse is over the list if all liste items can't fit into the list area. The height of the scrollbar handle indicates the number of visible items relative to the total number of items in the list.

* Drag the handle or use the mouse wheel to scroll the list up or down.
* Click above or below the handle to scroll one page up or down.
* Click on the thumbnails to scroll one item up or down.