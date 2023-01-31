This section contains datasets that have shown potential as candidates for our machine learning algorithms.

EVs - We want to create a machine learning algorithm that is focused on Colorado and that will attempt to recommend locations for future charging stations depending on a variety of factors.

EV data
* https://www.atlasevhub.com/materials/state-ev-registration-data/#data

This EV data set contains EV registrations in Colorado by ZIP code including the make and model of the vehicle. We are interested in the valid registrations signifying that these vehicles are in active use within the state.

EV charging stations
* https://afdc.energy.gov/stations/#/analyze?region=US-CO&country=US&fuel=ELEC&ev_levels=all&status=E&status=P

This EV charging station data set contains the location (coordinates and addresses) of each charging station within Colorado. We can view existing and planned stations and the network that the facility belongs to.

Additional report for consideration published by the National Renewable Energy Laboratory (NREL)
* https://www.nrel.gov/docs/fy17osti/68447.pdf

I want to make sure we can constrain the predictions that our algorithm is able to generate. This led me to search for a data set that would contain the coordinates for as many roads, highways, and interstates within Colorado as possible. I found this tool developed by the Census Bureau that is useful for getting primary and secondary roadway information:

* https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2021&layergroup=Roads