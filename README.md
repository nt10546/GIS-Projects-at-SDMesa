# GIS Projects at San Diego Mesa College

**Contact:** | [GitHub](https://github.com/nt10546) | nt10546@gmail.com

---
## About

GIS technician in training, with a B.S. in Computer Science from San Diego State University, and software engineer with 3+ years at Qualcomm supporting, and automating systems across Windows, Linux, Android, Automotive, and XR platforms. I'm earning my Geographic Information Systems Technician Certificate at San Diego Mesa College, where I use ArcGIS Pro, QGIS, and Python to build maps, manage geodatabases, and run spatial analysis for a variety of projects. My background in Python automation, SQL, and REST APIs carries into GIS through data collection, cleaning, and repeatable geoprocessing workflows. This repo contains a select work of projects I've done during the certificate program at San Diego Mesa College.

---
## Projects

| # | Project | Focus |
|---|---------|-------|
| 1 | [Project 1: Taipei Convenience Store Coverage](#project-1-taipei-convenience-store-coverage) | Research Poster |
| 2 | [Project 2: UFO Sightings Frequency Compared to Locations of Military Installations](#project-2-ufo-sightings-frequency-compared-to-locations-of-military-installations) | Multi-variate Map Design |

---
## Project 1: Taipei Convenience Store Coverage

**Course:** GISG 110: Introduction to Mapping and Geographic Information Systems

<sub>**Keywords:** ArcGIS Pro | Network Analysis | Service Area Analysis | Accessibility Analysis | Raster Analysis | Population Density | Cartography | Python | Research Poster</sub>

<p align="center">
  <img src="images/gisg110_taipeiconveniencestores.png" alt="A research poster containing an analysis of convenience store coverage in Taipei, Taiwan" width="800">
</p>

[Download the report (PDF)](pdfs/gisg110_poster_taipeiconveniencestores.pdf)


### Summary

This project asked how well Taipei's convenience stores serve its residents on foot. To do this, I built a walking network from the city's road data, generated 5-minute walk-time (5km/h walking speed) service areas for five convenience store brands (7-Eleven, FamilyMart, Hi-Life, OK Mart, and Shopee Xpress), and compared them against a population density raster to measure coverage in each of Taipei's 12 districts. The finished research poster includes a 1:50,000 map and inset maps that highlight where populated areas lack nearby stores.

### Results

- Citywide, 82.84% of Taipei's populated areas fall within a 5-minute walk of a convenience store.
- District coverage ranged from 89.16% in Songshan to 73.55% in Beitou, a gap of about 15.6 percentage points.
- Six districts fell below the citywide figure: Shilin (82.63%), Wanhua (81.83%), Wenshan (77.64%), Neihu (77.07%), Nangang (75.51%), and Beitou (73.55%). These districts sit on the city's borders, where much of the land is unpopulated, and mountainous, and many populated areas are rural or recently developed.
- 7-Eleven and FamilyMart account for 44.53% and 32.72% of total store coverage, about 77% combined. Hi-Life, OK Mart, and Shopee Xpress share the remaining 23%.

**Data sources:**
- Taipei City boundaries: [Map of Taipei City Limits](https://data.gov.tw/en/datasets/121199), Ministry of Digital Affairs, 2026
- Road network: [GIS Map of Roads with Width Exceeding 8 Meters in Taipei City](https://data.gov.tw/en/datasets/156810), Ministry of Digital Affairs, 2026
- Convenience store locations: OpenStreetMap contributors, queried through [Overpass Turbo](https://overpass-turbo.eu/), September 2026
- Population density: [Taiwan: High Resolution Population Density Maps + Demographic Estimates](https://data.humdata.org/dataset/taiwan-high-resolution-population-density-maps-demographic-estimates), Humanitarian Data Exchange, 2020 data

---
## Project 2: UFO Sightings Frequency Compared to Locations of Military Installations

**Course:** GISG 111: Geographic Information Systems and Cartography

<sub>**Keywords:** ArcGIS Pro | Choropleth Map | Graduated Symbols | Summarize Within | Geoprocessing | Spatial Pattern Analysis | Data Cleaning | Cartography | Bivariate Map</sub>

<p align="center">
  <img src="images/gisg111_UFOSightingsvsMilitaryInstallations.png" alt="A bivariate map showing the frequency of UFO Sightings compared with locations of Military Installlations" width="800">
</p>

[Download the report (PDF)](pdfs/gisg111_report_UFOvsMilitaryInstallations.pdf)


### Summary

This project asked whether UFO sightings in the lower 48 U.S. states are linked to the locations of military installations, where sighting hotspots occur, and which counties report the most sightings. To do this, I cleaned, and mapped a CSV of sightings, counted them per county with Summarize Within, and displayed them as a graduated color map. I then overlaid military base locations as graduated symbols sized by base area, so the two patterns could be compared across the country.

### Results

- A visual comparison shows sightings clustering near military bases, with a clear divide between the western and eastern U.S.
- Several hotspot counties sit in the southwestern deserts, where there are many Air Force bases and test facilities. Cook County, Illinois, and King County, Washington, are two additional hotspots.
- Los Angeles County had the most sightings with 1,744, followed by Maricopa County (1,240), King County (1,107), Cook County (815), and San Diego County (787). All five of those counties contain a significant military presence. 
- Of the three counties that contain the Nevada Test and Training Range, containing the infamous Area 51, (Lincoln, Nye, and Clark), only Clark County made the top 10, with 457 sightings.

**Data sources:**
- UFO sightings (1910 - 2014): [UFO Sightings CSV File](https://corgis-edu.github.io/corgis/csv/ufo_sightings/), CORGIS Datasets Project, accessed 2026
- Military base locations: [Military Bases](https://geodata.bts.gov/datasets/usdot::military-bases/about), Bureau of Transportation Statistics, accessed 2026
- County boundaries: [Counties](https://geodata.bts.gov/datasets/usdot::counties/about), Bureau of Transportation Statistics, accessed 2026

---
## Notes

Project files, raw data, and source documents are not hosted in this repository. Only finished maps and reports are shown, and data sources are cited in each project. Please respect your school's academic integrity policy, and do not submit it as your own.

