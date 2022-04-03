## Software Installation

This repository relies on a few different underlying packages to be successfully implemented into your organization's workflow. You'll need to get all of these packages installed before you can implement the data standard in this repository.  


***


### Installing QGIS

QGIS will serve as the primary GIS platform for this project. It's compatible to run on Linux, OSX, Windows, and BSD. You can install just a standard release (high recommended), or if you're a more advanced user you can install a nightly build. For an enterprise setting, it would probably make the most sense to install a long term release (LTR) version of QGIS. These are typically _fairly_ stable. If you want a more updated release as well, you can install that alongside your LTR installation! Newer releases will usually offer some upgraded features or tool. 

* Linux: There's a few different ways of installing for Linux. QGIS is also available for many different distros of Linux. For Ubuntu users, there is the UbuntuGIS Linux PPA, which has additional packages within it. There's also additional documentation on installing QGIS through the command line for both Ubuntu, and other common Linux distros. 
* Windows: QGIS can be installed either through the [OSGeo4W Network Installer](https://qgis.org/en/site/forusers/download.html).This is likely your best option as you can install just about everything you'll need all in one shot. If your internet connection is a bit lacking, then you can install QGIS through one of their standalone installers. 

* OSX: OSX Installation will be similar to Windows. Download the installer from the QGIS website and run it. 

### Install GDAL

The Geospatial Data Abstraction Library, or "GDAL" is a command line utility which allows for processing of GIS data. Specifically, OGR2OGR is one of the tools that will be used for converting between data types. This will allow you as the user to upload data into your database, and serve it out from the database into a file for your CAD program. 

* Windows: If you use the OSGeo4W installer, then you'll likely just have to check the box to install the GDAL Library. 

* Linux: If you installed the UbuntuGIS PPA, then you should be able to install dependencies and then run `sudo apt-get install gdal-bin`
This [Mothergeo](https://mothergeo-py.readthedocs.io/en/latest/development/how-to/gdal-ubuntu-pkg.html) link has some good information on installing GDAL on Linux. 



### Installing PostgreSQL / PostGIS





## Database Setup

### Schema Setup

### Database Table Setup

### Trigger Function Setup