**3 Views:**
* Resources – shows all resources from all monitors. Each resource has multiple measurements.
* Complex measurements – user can create there a new complex measurement. (Question: under which resource? A new one? Or maybe special resource for user measurements?)
* Graphs – show plots of selected measurements – either historical data or few last (newest) values.
  
  
**General:**
-	View can be also switched with the use of left and right arrows.
-	There is a status bar at the bottom of the page, that is used to display hints, success messages and errors.
-	Most of the elements have hints displayed there after the mouse-over event.
-	If there is an error (e.g. in login or http error in AJAX) than it also should be printed there. 


**Login:**
-	To login user has to click icon in the top menu.
-	Then a pop-up is shown, where login and password should be entered. 
-	If login is successful, the button changes to “log out”.
-	Otherwise, error is shown on a status bar.


**Resources View:**
-	You can choose list or grid view. 
-	You can choose simplified or detailed view. In detailed view, every measurement has its current (latest) value updated live.
-	Select all / deselect all measurements buttons. You can also select (deselect) particular measurements by clicking on the one you’re interested. 
-	Search bar: live filtering of resources and measurements. Searches for a text occurrence and if found then the resource (or measurement) is displayed. If user clicks on select all / deselect all then only currently visible items are selected.
-	The aforementioned selection means that those selected measurements will be displayed on the plot in Graphs View.
-	Complex measurements have to have “remove” button (if the user is logged in and is a created of the complex measurement). After clicking confirmation window is shown and in case of “yes”, the measurement is removed. 


**Complex Measurements View:**
-	First, user chooses measurement he/she is interested in. It’s done by clicking on “select measurement”
-	After that click, Resource View is shown with information that measurement is being selected (that can be cancelled) and then user clicks on particular measurement which is then selected for the complex measurement. The view is switched back to Complex Measurements View.
-	User has to type name of the complex measurement being created.
-	The same goes for aggregation time and interval.
-	At the end the user clicks on “create complex measurement” which should reset all entered data (or maybe not?) and send request to create new complex measurement.


**Graphs View:**
-	On the left side, there is a menu with all selected (via the Resource View) measurement that are displayed on the plot.
-	User can click on a particular measurement to hide it from the graph.
-	We can also add button to remove a measurement item (which is the same as deselecting it in Resource View).
-	On the right, there is a menu. User can choose “current measurement” which show plots with the current data, that is last xx data (I think that the pro. spec. doesn’t specify that). 
-	Or the user can choose historical data which. Then he/she has to choose date from and to and proper plots should be plotted.
-	There is also Export CSV button that should export data visible *currently* on the plot.
-	Free space is for the graph object itself.
