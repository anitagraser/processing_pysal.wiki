The PySAL toolbox is structured similarly to structure of other providers, e.g. 
![GDAL/OGR](https://underdark.files.wordpress.com/2015/02/gdal.png)

The groups are based on the [PySAL sub package structure](https://pysal.readthedocs.org/en/latest/library/index.html#sub-packages) to keep the structure easily recognizable for people used to PySAL.



**Processing tickets related to pySAL integration**

* [[OPEN] Add a "multiple input" option for attributes and other data types](http://hub.qgis.org/issues/12599) - To integrate max-p regionalization, it would be helpful to have a way to pass a "range of columns" (in this case all the years) to the script.
* [[OPEN] Add list or array output type](http://hub.qgis.org/issues/12600) - In order to be able to output some results (e.g. Local Moran's I values) for further use in other Processing scripts, it would be useful to have a list or array [output type in Processing](http://docs.qgis.org/2.6/en/docs/user_manual/processing/console.html#creating-scripts-and-running-them-from-the-toolbox)

**Implementation details to consider**

* Abstract the contiguity builder to work with OGR/QGIS data sources --> already work in progress
* Write weights to text file for reuse
* Output handling: 
 * Output can be spatial layer (--> load in QGIS) or numeric results (--> show as HTML in results viewer)
 * To facilitate interpretation of results, it would be nice to automatically load an appropriate style

