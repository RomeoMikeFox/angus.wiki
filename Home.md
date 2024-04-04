# 🐄 Holy cow, welcome to the Angus Wiki ! 🐄
<p align="center"><img src="https://github.com/RomeoMikeFox/angus/assets/12152362/8bc92201-9ada-49c0-b287-c682f0db3f6f" alt="Angus banner" /></p>

# What is Angus ?

Angus - *Aurora Navdata Generation Utility Software* - is a small software that generates basic navigation data to be used in sector files of IVAO ATC software - Aurora.

***

**Wait**, you don't care about Angus genesis and just want to know how to use it ? Ok, then see the [Getting started](Getting-Started) and [Using Angus](Using-Angus) pages for that...

***

[Aurora](https://ivao.aero/softdev/software/aurora.asp) is a software simulating radar environment for Air Traffic Controllers on [IVAO](https://ivao.aero/) network.  
The software uses sector files that define the whole structure of airspace depicted on the radar. A sector file contains :
- airport data such as location, runways, taxiways, gates ;
- airspace data such as ACC, TMA and CTR lateral limits ;
- navigation data such as waypoints, airways, terminal procedures ;
- ATC data such as available positions and their associated frequencies ;
- and more !

Most of these data may change every 28 days, according [AIRAC cycles](https://www.icao.int/airnavigation/information-management/Pages/AIRAC.aspx). Thus, to maintain an up-to-date sector file, one has to regularly update the sector file with latest available data.

Angus is there to help with this update process, by providing a quick way of updating basic navigation data of those sector files.  
Basic navigation data considered here is :
- Fixes and intersections (enroute and terminal)
- Navigation aids (VOR, DME and NDB)
- Airways

Angus is not generating this data from scratch. It is far less smart. It simply relies on a trusted worldwide navigation database that YOU provide, and extracts from it the data suitable for the considered airspace.

# Where to start ?

Whether you read the touching story of Angus or not, it is highly recommended to have a look at the [Getting started](Getting-Started) page, as some prerequisites are needed for the software to work !

Yet, it you think you already got what Angus deserves, then jump to the [Using Angus](Using-Angus) page for detailed how-to-use instructions.

Finally, if you need more details on how it works and what it does, then [How it works ?](How-It-Works) page is your next destination ! 😉