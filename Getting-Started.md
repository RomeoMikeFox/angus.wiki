# Prerequisites

## Java

Angus is a software developed in Java language version 8. Java is a widespread language, and is cross-platform compatible. Besides, it's the only programming language I know 😄.  
But, this technological choice comes with a little drawback... You need to have Java - or to be more precise a Java Runtime Environment - installed on your computer.

<p align=center><img src="https://www.oracle.com/a/ocom/img/cb71-java-logo.png" height="150px" alt="Java Logo" /></p>

So, to be able to use Angus, you need to have at least Java SE version 8, available [here](https://www.java.com/en/download/).
Angus is also compatible with any Java version higher than 8.

# Required input data

## Navigation Data

Angus is not generating navigation data from scratch, nor is getting it from the internet. You have to provide a navigation data set to the software so that it will be able to read it, extract and translate to your needs for Aurora.

### Which format ?

This navigation data has to be the same format as **X-Plane 12 format**.

<p align=center><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/X-Plane_12_logo.svg/347px-X-Plane_12_logo.svg.png" alt="X-Plane 12 Logo" /></p>  

Why X-Plane 12 format ? Because it provides some piece of information that no other common data format provides. Furthermore, its syntax is public and can be found on the [X-Plane developer blog](https://developer.x-plane.com/article/navdata-in-x-plane-11/) . Which makes it much easier to read and process.

Not the whole data set is needed. As Angus is processing fixes, navaids and airways, only 3 files of the data set are needed :
- `earth_fix.dat` : Contains all fix data on earth
- `earth_nav.dat` : Contains all navaid data on earth, such as VOR, NDB, DME, ...
- `earth_awy.dat` : Contains all airways segments on earth

Those files need to be located **in the same folder** on your computer. The folder may contain other files in it, Angus doesn't care.

### Where to get them ?

## Airspace definition