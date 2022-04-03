## Project Background

The State of Tennessee _("TN")_ rolled out a Next-Gen 911 _("NG911")_ implementation standard before the National Emergency Number Association _("NENA")_ [Standard](https://www.nena.org/page/Standards) was released. Traditionally, NG911 Addressing is done within an ESRI Environment for editing and maintaining the spatial layers required for dispatching. This solution is based on open source GIS software and allows for interoperability with existing spatial data formats. This allows the user to save a significant amount on licensing costs and focus on building high quality addressing data within their respective jurisdiction(s). This solution has been successfully deployed within TN. Our hope is that this project can be adopted by other agencies to help them with a cost-effective solution for addressing operations.

## Software Used

This project uses open source software to allow the user to take advantage of their fairly rich processing capabilities. The software used is as follows:
* [QGIS](https://qgis.org/en/site/): This will serve as the primary GIS software for this project. This is the open source equivalent to ArcGIS Desktop ("ArcMap"). QGIS will allow the user to perform editing, analysis, and mapping on your data. QGIS also integrates somewhat seamlessly with PostGIS. 
* [PostGIS](http://postgis.net/)/[PostgreSQL](https://www.postgresql.org/): PostGIS/PostgreSQL will be the database storage software used in this project. PostGIS allows for spatial data storage directly in a PostgreSQL database. This will give you the capability to store a significant amount of data in an enterprise database. PostGIS also gives you the ability to perform spatial operations directly within the database. 
* [GDAL/OGR](https://gdal.org/): GDAL is a command line utility which allows the user to translate vector (and some raster) data between given data formats. This can be used to import/export data into and out of PostGIS. Should your state require a shapefile data format (.shp), you can use GDAL to do the data transformation. 

