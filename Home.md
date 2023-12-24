This repository aims to create enties for [Home Assistant](https://www.home-assistant.io/).
It combines and impoves on work of others and verifies this with multiple data providers ... and adapts where possible. 
This is ongoing work but has proven working results

With issues, first check this [section](https://github.com/vingerha/gtfs2/wiki/6.-Issues-&-challenges)

* configuration via the GUI, no configuration.yaml needed
* Uses a route to further select start/end stops
* Shows next 10 departures on the same stretch start/end , including alternative transport lines if applicable
* allows to load/update/delete datasources in gtfs2 folder from the GUI
* Option to add gtfs realtime source/url
* Option to add gtfs realtime vehicle location source/url, generates geojson file which can be used for tracking vehicle on map card
* Option to add gtfs realtime alerts source/url
* A service to update the GTFS static datasource, e.g. for calling the service via automation
* translations: English and French

Sources working / tested (per Dec 2023):

| Provider | Type | Static | RT Trip | RT Vehicle Pos. | RT Alerts |
| --- | --- | --- | --- | --- | --- |
| Zou 06 | region | link | link | link | link |
| PalmBus Cannes | City | link | link | link | link |
| Metz | City | link | link | link | link |
| Orleans | City | link | link | link | link |
| Brussels | City | link | link | link | link |
| Vilnius | City | link | link | link | link |
| San Fransisco Bay | City | link | link | link | link |
| Germany | Country | link | link | link | link |
| Sweden | Country | link | link | link | link |
| Finland | Country | link | link | link | link |
| Netherlands | Country | link | link | link | link |


- Zou 06 (France), static and realtime
- Metz (France), static
- Orleans (France), static and realtime
- Brussels (Belgium), static
- Vilnius (Letland), static
- Germany (trains), static and realtime
- Sweden (buses), static
- Finland (buses), static and real time
- Bay Area SanFrancisco (USA), static only, realtime fails as using deviating format in their url (aspx)
- Netherlands, buses, trains and subways, static and real time and alerts
- Palmbus Cannes (France), static and realtime and vehicle positions and alerts

Sources with issues:
- Switzerland-wide, works partially. Static data direction not always working (try reverse direction). Trains route_type not matching basic gtfs value, will be fixed over time
