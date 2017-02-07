# Design
## Apple guidelines
Follow the Apple guidelines as much as possible and insofar available. This should give usage familiarity to the user of the app. This also means that the standard viewcontrollers offered by Apple will be used.

## Autolayout
The app will be based on autolayout, so that it can be viewed on any size, landscape or portrait.

## High level design
### Top - master/detail
At the top  is a master-detail viewcontroller. The master will present the list (or lists if we move to a tabController) of products. The detail will show an individual product, based on the selection of a product in the master. This design will morph into a navigation controller on an iPhone.
### Level 1 - navigation
The master and detail contain a dummy navigation controller, which allows to add a navigation bar.
### Level 2-detail - pageviewcontroller
The info of a product has been divided into separate pages. The user can switch the pages by swiping left-right.

### Level 3-pageviewcontroller pages
Each page is a dynamic tableViewController with custom cells. The custom cells are mostly filled with standard interface elements.