## List of [trucking parameters]() supported by TollGuru
</br>

These parameter can be passed in <b>truck</b> argument .
<br/>

|Parameter| Description|
|---------|------------|
|shippedHazardousGoods|**string** <br/> **Enum:**"explosive" "gas" "flammable" "combustible" "organic" "poison" "radioActive" "corrosive" "miscellaneous"<br/>List of hazardous materials in the vehicle. The names correspond to [HAZMAT classes 1 to 9.]("https://www.fmcsa.dot.gov/sites/fmcsa.dot.gov/files/docs/Nine_Classes_of_Hazardous_Materials-4-2013_508CLN.pdf")</br> For example, explosive is Class 1 and so on.|
|height|**number**<br/>Vehicle height in **feet**. The provided value must be between 0 and 50.If vehicle height is not specified, incorrect tolls may be calculated on New York Thruway and other toll roads where tolls are based on axles and weight.|
|width|**number**<br/>Vehicle width in **feet**. The provided value must be between 0 and 50.|
|length|**number**<br/>Vehicle length in **feet**. The provided value must be between 0 and 300.

<br/>

Explore moretrucking parameters [here](https://dev.api.tollguru.com/calc/documentation#tag/Tolls-between-Origin-destination-waypoints/paths/~1here/post)