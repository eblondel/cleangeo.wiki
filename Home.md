# cleangeo - Cleaning geometries from spatial objects in R

[cleangeo](https//github.com/eblondel/cleangeo) provides a set of utility tools to inspect spatial objects, facilitate
handling and reporting of topology errors and geometry validity issues. Finally, it provides a geometry cleaner that will fix all geometry problems, and eliminate (at least reduce) the likelihood of having issues when doing spatial data processing.

***
With the aim to guarantee the sustainability of cleangeo, cleangeo is currently seeking for **institutional** or **individual** [**sponsors**](#package_development_funding) to fund the package development in order to (1) enhance and strenghten existing functionalities, (2) provide new features, and (3) ensure timeley maintenance and users support.

If you wish to sponsor cleangeo, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com) 

***

For citation, please use the DOI [![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.31807.svg)](http://dx.doi.org/10.5281/zenodo.31807)

Do you need support to use ``cleangeo``? You may consider to:
* ask on [http://stackoverflow.com](http://stackoverflow.com/search?tab=newest&q=cleangeo)
* create a ticket in Github

Do you use ``cleangeo``? your feedback is welcome! You may consider to:
* report a [bug](#package_issues)
* send suggestions either by [email](mailto:emmanuel.blondel1@gmail.com?subject=cleangeo)

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Success stories**](#success_stories)<br/>
[**4. Credits**](#package_credits)<br/>
[**5. Fundings**](#package_development_funding)<br/>
[**6. User guide**](#user_guide)<br/>
[6.1 Install cleangeo](#install_guide)<br/>
[6.2 Inspect spatial objects](#inspecting_geoms)<br/>
[6.3 Clean spatial objects](#cleaning_geoms)<br/>
[**7. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>
### 1. Overview and vision
***

R provides a lot of facilities to read and manipulate spatial data. We can mention some packages such as:

* ``sp``, which provides a set of classes and methods to handle spatial objects
* ``maptools``, a set of tools for reading and handling Spatial Objects
* ``rgdal``, which provides an interface to the well-known [Geospatial Data Abstraction Library (GDAL)](http://www.gdal.org/)
* ``rgeos``, which provides an interface to the widely used [Geometry Engine, Open Source (GEOS)](http://trac.osgeo.org/geos/) library. 	  	
  	
The main problem comes when spatial objects do not have valid geometries, or expose different types of geometry errors (e.g. orphaned holes), which prevents any easy spatial data processing.  	
  	
``cleangeo`` was built in order:

* to facilitate handling and catching rgeos geometry issues
* to provide a tool to **clean** and **validate** the spatial objects, prior any geoprocessing

<a name="package_status"/>
### 2. Development status
***

[![Build Status](https://travis-ci.org/eblondel/cleangeo.svg?branch=master)](https://travis-ci.org/eblondel/cleangeo)
[![CRAN_Status_Badge](http://www.r-pkg.org/badges/version/cleangeo)](http://cran.r-project.org/package=cleangeo)
[![Github_Status_Badge](https://img.shields.io/badge/Github-0.2-blue.svg)](https://github.com/eblondel/cleangeo)

Check the [Change History] (https://github.com/eblondel/cleangeo/wiki/Change-History) which provides a list of fixes and improvements by milestone.

Check also the [**success stories**](#success_stories) to see how and where **cleangeo** is used!

<a name="success_stories"/>
### 3. Success stories
***

While the **cleangeo** is still growing, it is worth mentioning that its user community is growing, and positive feedback and acknowledgments were provided about its use. Support was provided to users either by supplying examples and help or even by improving the package (enhancements, bug fixing).

Some projects using ``cleangeo``:

* [Ocean Health Index](https://github.com/OHI-Science)
* [UNHCR Iraq Information Management](https://github.com/unhcr-iraq)
* [UN-FAO Fisheries Global Information System (FIGIS)](https://github.com/openfigis)
* [EU FP7 CityPulse Project](https://github.com/CityPulse)

<a name="package_credits"/>
### 4. Credits
***

Did you use ``cleangeo`` in your work?

We would be very grateful if you can add a citation in your published work. By citing ``cleangeo``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. For this, please use the DOI [![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.31807.svg)](http://dx.doi.org/10.5281/zenodo.31807)

<a name="package_development_funding"/>
### 5. Project Fundings
***

The [cleangeo](https://github.com/eblondel/cleangeo) package is borned from a volunteer development initiative to facilitate cleaning of geometries from spatial objects in R, hence to allow a better and more accurate geoprocessing when performing geospatial analyses.

Currently, the project is seeking for **funding opportunities** in order to make the package growing with **new functionalities**, **improvements**, guarantee a **quality maintenance** of the R package and users support, hence ensuring the sustainability of the [cleangeo](https://github.com/eblondel/cleangeo) project. If you wish to make a **donation** to acknowledge for the work accomplished so far, please contact us.

Here below a list of enhancements for which we seek funds:

Task	    | Description | Ticket
------------|-------------| ------
			|			  |

<a name="user_guide"/>
### 6. User guide
***

<a name="install_guide"/>
#### 6.1 How to install cleangeo in R

Package can be installed either from Github (latest)
```
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github to install cleangeo. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("devtools")
install_github("eblondel/cleangeo")
```

The latest release can be installed by the specifying the name of the release as ``ref`` value in ``install_github``. See https://github.com/eblondel/cleangeo/releases for the list of releases (note: a release is generally made when package is published to CRAN).

```R
require("devtools")
install_github("eblondel/cleangeo", ref= "v0.1-2")
```

<a name="inspecting_geoms"/>
#### 6.2 Inspecting geometries from spatial objects

Let's load some sample data in R:

```R
require(maptools)
file <- system.file("extdata", "example.shp", package = "cleangeo")
sp <- readShapePoly(file)
```

``cleangeo`` first allows to inspect spatial objects, and detect eventual issues:

```R
sp.report <- clgeo_CollectionReport(sp)
sp.summary <- clgeo_SummaryReport(sp.report)
```

The output indicates that 2 spatial objects have a problem of geometry validity.

<a name="cleaning_geoms"/>
#### 6.2 Cleaning geometries from spatial objects

Cleaning spatial objects is very easy:

```R
sp.fixed <- clgeo_Clean(sp, verbose = TRUE)
```

Let's analyse the new spatial objects:

```R
sp.fixed.report <- clgeo_CollectionReport(sp.fixed)
sp.fixed.summary <- clgeo_SummaryReport(sp.fixed.report)
```
And that's it! Now your spatial objects have clean geometries, you can safely do some spatial data processing on it. 

<a name="package_issues"/>
### 7. Issue reporting
***

Issues can be reported at https://github.com/eblondel/cleangeo/issues
