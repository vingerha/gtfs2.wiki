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

| Provider | Geo | Type* | Static | RT Trip | RT Vehicle Pos. | RT Alerts | Link |
| --- | --- | --- | --- | --- | --- | --- |  --- |
| Zou 06 | region | B | x | x |  |  | [link](https://transport.data.gouv.fr/datasets/lignes-des-reseaux-de-transport-zou-en-provence-alpes-cote-dazur/)|
| PalmBus Cannes | City | B | x | x | x | x | [link](https://transport.data.gouv.fr/datasets/horaires-theoriques-et-temps-reel-gtfs-gtfs-rt-du-reseau-palmbus-cannes-pays-de-lerins) |
| Metz | City | B | x | |  | | [link](https://transport.data.gouv.fr/datasets/fichiers-gtfs-eurometropole-de-metz) |
| Orleans | B |  City | x | x |  | | [link](https://transport.data.gouv.fr/datasets/gtfs-et-gtfs-rt-reseau-tao-orleans-metropole-1) |
| Brussels | City | B | x | | | | [link](https://data.stib-mivb.be/pages/home/) | 
| Vilnius | City | B | x | || | [link](https://www.transit.land/feeds/f-u99z-s%C4%AEsusisiekimopaslaugos) |
| San Fransisco Bay | B, T | City | x | ||  | [link](https://www.bart.gov/schedules/developers/gtfs) |
| TER France | Country | R | x | x | | | [link](https://transport.data.gouv.fr/datasets/horaires-des-lignes-ter-sncf) |
| Germany | Country, Region, Local | B, T, R, M | x | x |  | | [link](https://gtfs.de/en/feeds/) |
| Sweden | Country | B | x | x | || | [link](https://www.trafiklab.se/api/trafiklab-apis/gtfs-sweden/) |
| Finland | Country | B | link | link | link | link |
| Netherlands | B, T, R, M | Country | link | link | link | link |

*Types: B(us) T(ram), R(ail), M(etro)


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
