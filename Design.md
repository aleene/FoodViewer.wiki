# Design
## Apple guidelines
Follow the Apple guidelines as much as possible and insofar available. This should give usage familiarity to the user of the app. This also means that the standard viewcontrollers offered by Apple will be used.

## Autolayout
The app will using autolayout, so that it can be viewed on any size, landscape or portrait. In principle no specific designs for specific size classes will be used. 

An exception is the popover, which only available on the iPad and needs special work to adapt to smaller size classes.

## High level design
The relation between screens is defined in the Storyboard and uses standard Apple view controllers.
 
### Top-level : master/detail
At the top-level is a master/detail viewcontroller. The master will present the list (or lists if we move to a tabController) of products. The detail will show an individual product, based on the selection of a product in the master. This design will morph into a navigation controller on an iPhone.

### Level 1 : navigation
The master and detail contain a dummy navigation controller, which allows to add a navigation bars to the view controllers.

### Level 2-master : tableViewController
The navigation controller embedded in the master controller contains a dynamic tableview controller with custom cells. The navigation bar contains a button for preferences and for scanning.
 
### Level 2-detail : pageviewcontroller
The info of a product has been divided into separate pages. The user can switch the pages by swiping left-right.

### Level 3-pageviewcontroller pages
Each page is a dynamic tableViewController with custom cells. The custom cells are mostly filled with standard interface elements.