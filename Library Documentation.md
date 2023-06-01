
# Widgets

## [Canvas widget](https://rwth-acis.github.io/syncmeta/syncmeta6/widget.xml)
This is the main widget of the SyncMeta framework. It is used to create and edit models as well as metamodels.

## [Palette widget](https://rwth-acis.github.io/syncmeta/syncmeta6/palette.xml) 
Palette of elements that can be put on the canvas widget
 [Activity widget](https://rwth-acis.github.io/syncmeta/syncmeta6/activity.xml) Widget that gives awareness of activities of other users
## [Attribute widget](https://rwth-acis.github.io/syncmeta/syncmeta6/attribute.xml) 
Edit model attributes
## [Import/Export widget](https://rwth-acis.github.io/syncmeta/syncmeta6/debug.xml) 
Import/Export/Delete (meta-)models and guidance models. Download activity list as JSON
## [Viewcontrol widget](https://rwth-acis.github.io/syncmeta/syncmeta6/viewcontrol.xml) 
Import/Export/Delete viewpoint and views.
## [Export widget](https://rwth-acis.github.io/syncmeta/syncmeta6/export.xml) 
Export the design to JSON.
## [IMSLD Export widget](https://rwth-acis.github.io/syncmeta/syncmeta6/imsld_export.xml) 
Export the design as ZIP (in the IMSLD format) or link the design to [ILDE](http://ilde.upf.edu/)

## [Widget Container](https://github.com/rwth-acis/syncmeta/blob/main/src/widgets/widget.container.ts)
On container to host them all. Contains the canvas widget, attribute widget, the palette widget, the activity widget and the debug widget.


Screenshot of the widget container: [[assets/images/widget-container.jpg| Widget Container]]

## Inter-Widget Communication(IWC)

For the __local__ communication between the various widgets of the SyncMeta the [new IWC library](https://github.com/rwth-acis/syncmeta/blob/main/src/es6/lib/IWCWrapper.js) from the chair is used.
