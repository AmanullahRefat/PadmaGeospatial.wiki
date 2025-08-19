Project Title: Cyclone Shelter Accessibility Satisfaction Index (CSASI) for Coastal Bangladesh

Client: Professor, Department of Geography and Environment, University of Dhaka

Location: Coastal Areas of Bangladesh

Objective: To develop a quantitative index that measures the satisfaction of vulnerable coastal populations with their access to cyclone shelters, moving beyond simple distance-based analysis.

Methodology
The project was executed in several phases, integrating multiple geospatial datasets and analytical techniques:

Data Acquisition & Preparation:

Road Network: We digitized and verified the complete road network from high-resolution satellite imagery and existing government data, classifying roads by type (paved, unpaved, footpath). Each road type was assigned a realistic travel speed.

Land Use/Land Cover (LULC): Using Sentinel-2 satellite imagery, we performed a supervised classification in Google Earth Engine to map different LULC types (e.g., agricultural land, water bodies, built-up areas). Each LULC type was assigned a "friction" value representing the difficulty of travel across it.

Population Data: High-resolution gridded population data was used to understand population distribution.

Shelter Locations: All official cyclone shelter locations were geocoded using GPS coordinates.

Cost-Distance Analysis:

Instead of simple straight-line distance, we created a "cost surface" that represented the time and effort required to travel across the landscape. The road network (with varying speeds) and LULC friction values were combined to create this surface.

Using ArcGIS Spatial Analyst, we ran a cost-distance analysis from each cyclone shelter to determine the realistic travel time from every point in the study area to the nearest shelter.

Index Development (CSASI):

The final Cyclone Shelter Accessibility Satisfaction Index (CSASI) was calculated by combining the travel time raster with the population density data.

This produced a final map that clearly visualizes which communities have high, medium, and low levels of satisfaction with their shelter access, providing a powerful tool for disaster management.

Outcome & Impact
The CSASI provides a nuanced and realistic view of accessibility, highlighting communities that, while geographically close to a shelter, may be cut off by rivers, difficult terrain, or poor road conditions. The final report and maps are now being used by disaster management agencies to:

Identify priority areas for building new shelters.

Pinpoint locations where road infrastructure needs improvement.

Develop more effective and targeted evacuation plans.