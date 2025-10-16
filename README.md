# Nigeria Ward Mapping Tool

![Ward Map_image 1](/Images/Snapshot%201.png)

<a href="https://www.google.com/maps/d/u/0/viewer?mid=1RsNMNKGVFmK0Vyy_4dx6bERD-yl5-qk&ll=9.340705528570536%2C7.879372821579228&z=7" target="_blank">Link to the Nigeria Ward Mapping Tool</a>

## Introduction

The Nigeria Ward Mapping Tool is a **Map visualization project** designed to bridge a critical gap in Nigeria’s geospatial data landscape. It provides an interactive map that displays all Nigerian wards, complete with their GPS coordinates, enabling users to visualize and explore administrative boundaries at the most granular level.
While data is often available at the State or Local Government Area (LGA) level, ward-level mapping—which is essential for planning, monitoring, and community-level interventions—has largely been inaccessible or unavailable in a public-friendly format. This project aims to change that by converting raw, tabular GPS data into a usable, interactive map powered by Google Maps.

## Problem
Despite Nigeria having over 8,000 wards spread across 774 LGAs, there is no publicly accessible digital platform that visualizes these wards geographically.
This presents significant challenges for **NGOs and development organizations**, who need accurate location data for targeting interventions. **Researchers and data analysts**, who often struggle to geocode ward-level data for spatial analysis. **Businesses and planners**, who need fine-grained data for expansion, logistics, or field operations.

Most existing data sources only map down to the LGA level, which limits decision-making accuracy and efficiency. The absence of ward-level visualization also increases the risk of duplicate coverage, inefficient resource allocation, and poor tracking of on-the-ground activities.


 ## The Solution
![Ward Map_image 1](/Images/Snapshot%202.png)
The Nigeria Ward Mapping Tool provides a solution by using Google Maps to visualize all wards as clickable points on an interactive map. Each marker contains relevant details such as:

 - State Name

 - LGA Name

 - Ward Name

 - Latitude & Longitude Coordinates

 - District

 Users can zoom in to explore specific areas or search for wards by name. This not only improves accessibility to granular data but also creates a visual reference system that can be used across sectors.

## Skills Employed

This project demonstrates a combination of technical, data management, and analytical skills:

 - **Data Collection**: Used KoboCollect to gather ward-level location data from field sources and administrative datasets.

 - **Data Cleaning & Validation**: Employed Microsoft Excel to clean, organize, and validate data, ensuring accuracy of ward names, coordinates, and administrative hierarchies (State → LGA → Ward).

 - **Data Structuring**: Converted cleaned Excel data into a CSV format suitable for geospatial visualization.

 - **Web Mapping Integration**: Integrated the dataset into Google Maps plotting each ward using its latitude and longitude coordinates.

 - **Problem-Solving & Visualization**: Applied analytical reasoning to translate raw data into a visual, user-friendly format that supports research, planning, and monitoring.



  ### Tools Used and Implementation

- **KoboCollect (Data Collection)**:
KoboCollect was used to collect GPS coordinates and ward information directly from field data sources and official administrative lists. This ensured that every entry corresponded to a real geographic location.

 - **Microsoft Excel (Data Cleaning)**:
The raw data was processed in Excel to remove duplicates, correct naming inconsistencies, and format coordinates for mapping. Excel’s data validation and lookup functions were leveraged to maintain data integrity.

 - **Google Maps API (Visualization)**:
The cleaned dataset was uploaded and plotted on Google Maps using the Google Maps JavaScript API. Each point represents a ward, with interactive markers displaying ward details upon clicking.

## Impact / Usefulness for NGOs and other stakeholders
This tool has wide-reaching benefits across multiple sectors:

 - **For NGOs and Humanitarian Agencies**:
It supports better planning and coordination of projects such as immunization drives, voter education, relief distribution, and data collection activities. By knowing exactly where wards are located, organizations can design targeted interventions and monitor coverage more efficiently.

 - **For Researchers and Data Analysts**:
It simplifies the process of spatial analysis, providing a ready-made, accurate reference for overlaying research datasets at the ward level. This improves the quality and granularity of insights drawn from national or subnational studies.

 - **For Businesses and Planners**:
Private sector organizations can leverage the map to identify new markets, plan distribution routes, and analyze population clusters within specific wards.

 - **For Government and Policy Makers**:
It promotes data-driven decision-making and helps improve geospatial planning for resource allocation, monitoring, and evaluation.

 ## Conclusion

  The Nigeria Ward Mapping Tool transforms static location data into a dynamic, interactive platform that promotes accessibility, accuracy, and insight-driven planning. By leveraging data collection tools like KoboCollect, cleaning and structuring data in Excel, and visualizing it through Google Maps, this project demonstrates how data, technology, and visualization can converge to solve real-world problems in governance, development, and research.