# Prerequisites

## Java

Angus is a software developed in Java language version 8. Java is a widespread language, and is cross-platform compatible. Besides, it's the only programming language I know 😄.  
But, this technological choice comes with a little drawback... You need to have Java - or to be more precise a Java Runtime Environment - installed on your computer.

<p align=center><img src="https://www.oracle.com/a/ocom/img/cb71-java-logo.png" height="150px" alt="Java Logo" /></p>

So, to be able to use Angus, **you need to have at least Java SE version 8**, available [here](https://www.java.com/en/download/).
Angus is also compatible with any Java version higher than 8.

# Required input data

## Navigation Data

Angus is not generating navigation data from scratch, nor is getting it from the internet. You have to provide a navigation data set to the software so that it will be able to read it, extract and translate to your needs for Aurora.

### Which format ?

This navigation data has to be the same format as **X-Plane 12 format**.

<p align=center><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/X-Plane_12_logo.svg/347px-X-Plane_12_logo.svg.png" alt="X-Plane 12 Logo" /></p>  

Why X-Plane 12 format ? Because it provides some piece of information that no other common data format provides. Furthermore, its syntax is public and can be found on the [X-Plane developer blog](https://developer.x-plane.com/article/navdata-in-x-plane-11/) . Which makes it much easier to read and process.

Not the whole data set is needed. As Angus is processing fixes, navaids and airways, only 3 files of the data set are needed :
- `earth_fix.dat` : Contains all worldwide fix data
- `earth_nav.dat` : Contains all worldwide navaid data, such as VOR, NDB, DME, ...
- `earth_awy.dat` : Contains all worldwide airways segments

Those files need to be located **in the same folder** on your computer. The folder may contain other files in it, Angus doesn't care.

### Where to get them ?

As stated previously, the navigation data that is understood by Angus is the one using the X-Plane 12 format. **But**, you don't need to own X-Plane 12 to get valid navigation data set.  
Up-to-date worldwide navigation dataset are mainly available at :
- <img src="https://navigraph.com/favicon.ico" height="12px" alt="" /> [Navigraph](https://navigraph.com/simulators/x-plane)
- <img src="https://www.aerosoft.com/media/unknown/8b/0f/57/as-favicon.ico" height="12px" alt="" /> [Aerosoft NavDataPro](https://www.aerosoft.com/en/shop/flight/p3d-fsx/flight-simulator-x/tools-missions/1749/navdatapro-single-dataset#:~:text=X%2DPlane%2011-,X%2DPlane%2012,-Other%20add%2Dons)

Those two companies provide updated navigation data for X-Plane 12 - and many other simulators or add-ons for those sims - every AIRAC cycle.  
Get the latest data from one of these providers, extract at least the 3 files required by Angus into a folder, and that's it !

Of course, stock X-Plane 12 navigation data are compatible with Angus, but their validity regarding latest AIRAC cycles is not guaranteed.

## Airspace definition

In order to extract data of interest for your sector file(s), you have to provide Angus with an airspace definition file.  
This file defines one or more airspace essentially by essentially their geographic lateral limits. It's only through this definition that Angus will be able to filter and extract from the worldwide database the data you need.

An example of airspace definition csv file is provided with Angus.

### File format

This file must be of `.csv` type, with values separated by semicolon `;`. Its first line will always be ignored as it is reserved for the headers.
The following lines will each contain an airspace definition.

An airspace definition consists of multiple parameters, which are : (parameters marked with <sup>*</sup> are mandatory)
- **Name**<sup>*</sup> : for display purposes in the software UI only
- **DataFileName**<sup>*</sup> : the name of the files produced by the software, without the file extension
- **Coordinates**<sup>*</sup> : a list of geographic coordinates (latitude & longitude) defining the airspace horizontal limits
- **Buffer** : the buffer, in nautical miles, to consider data out of the airspace defined just above
- **Airports** : list of airports within the defined airspace for which you need all navigation data even if outside the defined airspace

Here is a preview of an airspace.csv file example opened in Microsoft Excel :
<p align=center><img src="https://github.com/RomeoMikeFox/angus/assets/12152362/841142fe-327e-469b-87a9-11daf6270fd3" alt="Example of an airspace csv file in Excel" /></p>

In a csv file, each defined airspace must have a **unique** Name and a **unique** DataFileName, or they will be ignored by the software.

### Fields syntax

#### Name
The **Name** parameter can be anything that is readable. Yet, for convenience, use short names, such as `LFBB` or `Réunion & Mayotte`.

#### DataFileName
The **DataFileName** parameter must be alphanumeric characters, with **no spaces** and **no special characters** such as accents, punctuation signs, etc. This parameter should be set according you Aurora ISC definition.

#### Coordinates
The list of coordinates must follow a precise syntax. Let's say your airspace is defined by 4 geographical points `lat1, lon1`, `lat2, lon2`,`lat3, lon3`,`lat4, lon4` - where `lat` stands for latitude, and `lon` stands for longitude.

In the coordinates list, each point is separated from the other using a comma `,`. For a given point, latitude and longitude are separated by a colon `:`, with latitude first, then longitude.

So, for your airspace, the coordinates list must be : `lat1:lon1,lat2:lon2,lat3:lon3,lat4:lon4`.

No spaces, no need to add back the first point at the end of the list to close the contour.

#### Buffer
Numbers only. Recommended value for standard "land" airspace, around 75NM. For oceanic or large airspace, one can increase a bit the value, for example 150.

If the parameter is not set, default value of 75NM will be used by the software.

#### Airports
The airport list consists of a list of ICAO codes of airports. ICAO codes are separated by a comma `,`. **No spaces** are allowed.

Example : `LFXX,LFYY,LFZZ`

### Tools to produce the csv file

CSV files usually pure text files. However, you can - and we recommend to - use Excel or any similar spreadsheet software to easily write or modify your airspace definition file.
Just make sure when saving your CSV file that you respect the required format, i.e. the `;` as value separator.

Regarding the coordinates, you can use the [IVAO Shape Builder](https://www.romeomikefox.fr/ivao/shape_builder.html) tool to transform your airspace coordinates to the required format by selecting `Angus (Airspace CSV)` as the output format.
