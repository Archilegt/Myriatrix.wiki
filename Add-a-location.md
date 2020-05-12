This is a modified and extended version from the [original tutorial](https://github.com/NaturalHistoryMuseum/scratchpads2/wiki/Add-locations-and-specimens#adding-a-location).

1. From the Admin menu go to Content.  
2. Go to the content type Location and click on Add.  

![Add Location](https://github.com/Archilegt/Myriatrix/blob/master/Add%20Location%20wiki%20tutorial/Location1.png)  

3. Enter a **unique** location identifier.  

![Add Location](https://github.com/Archilegt/Myriatrix/blob/master/Add%20Location%20wiki%20tutorial/Location2.png)  

4. Add a georeference. Two options are available:  
* Option 1. Adding a point: Click on the Point tab, left-click on the desired place for the map to add a point. The point can be deleted with right click if necessary. Note that the field "Point" under the map will be populated with [decimal latitude](http://rs.tdwg.org/dwc/terms/decimalLatitude) and [decimal longitude](http://rs.tdwg.org/dwc/terms/decimalLongitude) with 14 decimal places. That level of precision is undesired, unless you are mapping molecules or atoms. Keep false precision at bay by manually truncating the string to a maximum of five decimal places. Round the last digit appropriately.  

![Add Location](https://github.com/Archilegt/Myriatrix/blob/master/Add%20Location%20wiki%20tutorial/Location3.png)  

* Option 2. Adding coordinates: Enter the [decimal latitude](http://rs.tdwg.org/dwc/terms/decimalLatitude) and [decimal longitude](http://rs.tdwg.org/dwc/terms/decimalLongitude) in the field below the map. Limit your decimal places to a maximum of five.  

![Add Location](https://github.com/Archilegt/Myriatrix/blob/master/Add%20Location%20wiki%20tutorial/Location4.png)  

5. Click on the "Extra Fields" tab for additional optional fields.
6. Select a Continent/Ocean from the drop down menu.
7. Select a Country from the drop down menu.
8. Use the Locality field to enter information that is not covered in any of the fields above.
9. Fill the field "Geodetic Datum". If you used georeferencing option 1, the [geodetic datum](http://rs.tdwg.org/dwc/terms/geodeticDatum) of the displayed map is WGS84.
10. Fill other fields as desired. If in doubt, consult the [Darwin Core quick reference guide](https://dwc.tdwg.org/terms/).  

![Add Location](https://github.com/Archilegt/Myriatrix/blob/master/Add%20Location%20wiki%20tutorial/Location5.png)  

11. Click Save.  

![Add Location](https://github.com/Archilegt/Myriatrix/blob/master/Add%20Location%20wiki%20tutorial/Location6.png)  



***
A quick and funny guide to what the number of digits in your coordinates means:  
 
![Coordinate precision](https://imgs.xkcd.com/comics/coordinate_precision.png)  
Permanent link to this comic: https://xkcd.com/2170/