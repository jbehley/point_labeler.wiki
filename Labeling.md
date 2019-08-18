# Labeling

There are some tools and features that should make it possible to easily label even complicated point clouds.

<img src="https://user-images.githubusercontent.com/11506664/63230050-ee4b9080-c207-11e9-93f5-43fdde367b0d.png" width="500">

LMB = Left Mouse Button
RMB = Right Mouse Button

## Labels

The currently active label that will be used to label points is selected from the colored label buttons in the toolbox.

## Tools

The **brush tool** <img src="https://github.com/jbehley/point_labeler/blob/master/assets/brush.png" width=20 height=20> is used to "paint" the selected label onto an area around the current mouse cursor position by pressing the LMB. The size of the area that will be labeled can be selected by using the slider below the tool buttons or by selecting a specific size from the numbered buttons above.

The **polygon tool** <img src="https://github.com/jbehley/point_labeler/blob/master/assets/polygon.png" width=20 height=20> labels all points inside a given polygon. The polygon is defined by selecting corner points with the LMB. The polygon is completed by pressing the RMB.

## Overwrite Labels

If the overwrite mode is active <img src="https://github.com/jbehley/point_labeler/blob/master/assets/overwrite_on.png" width=20 height=20>, i.e., the button is pressed/down, the aforementioned labeling tools will just overwrite or replace all labels inside the tool area.  If the overwrite mode is deactivated <img src="https://github.com/jbehley/point_labeler/blob/master/assets/overwrite_off.png" width=20 height=20> the labeling tool will only replace unlabeled points, i.e., already labeled points will not be relabeled.

## Filter Labels

As a general strategy, the annotator should label easily accessible objects in the beginning,
then all the points belonging to a certain class can be hidden from view so that
previously occluded points can be accessed.

After you activate the `Filter Labels` button <img src="https://github.com/jbehley/point_labeler/blob/master/assets/filter.png" width=20 height=20> you can <kbd>Ctrl</kbd> + LMB on a label to hide/show it in the window.
A dashed blue line around a label button indicates that the filtering is active and the class is hidden from the view.