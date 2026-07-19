# Overview

GTFS2 supports five Home Assistant Actions:

<img width="836" height="731" alt="actions" src="https://github.com/user-attachments/assets/c74ec1b3-5eeb-4633-b303-a81b78d5bffc" />

# Action 1: Download GTFS static data

You can use this Action to automate updating the static data from your transit provider.

This Action will erase any files with the same name in gtfs2 folder, download a new zip file, and extract and import the data.

![image](https://github.com/vingerha/gtfs2/assets/44190435/54bd35d9-c9f5-4bae-bb79-5e7073bff4c7)

The `Remove feed info` option is in case you have errors related to the file `feed_info.txt` in the zip file. This option allows you to remove this from the zip file before it gets imported into the database.

# Action 2a. Download GTFS real-time data

This Action downloads GTFS real-time data to a local file.

You can use this Action to avoid making multiple downloads from the same real-time data source for different trips. For example: you have multiple routes set up from a single GTFS data source. To avoid GTFS2 calling externally for each route and collecting a larger set of data every minute multiple times, you can choose to download via a single call, and configure your routes to use the locally-created real-time data file instead.

> [!NOTE]
> This approach can apply to all GTFS real-time sources, e.g. TripUpdates, VehicleLocations, Alerts

![image](https://github.com/vingerha/gtfs2/assets/44190435/7921fb97-d20b-4dfb-a14e-0334640b97d5)

## Options 

> [!NOTE]
> The file downloaded by this Action will have a `.rt` extension added to the name that was entered

*API key*: Usually a long, random-looking string that you got from your transit provider
*API key name*: This depends on the service provider. Common API key names are:
  - `Authorization`: The default value, and covers key previously labeled as `api_key`
  - `x_api_key`
  - `apiKey`
  - `ocp_apim_subscription_key`

You are free to type in any key name that applies to your provider requirements.

If your provider requires an authentication method with a (x_)api_key, you can apply that either in an HTTP header or as part of the URL's query parameters. Check with the transit provider to know which method applies.

*Debug output*: For convenience when debugging this Action, GTFS2 can create a human-readable file in your `www/gtfs2` folder. This can help identify if your provider includes the details for your route/trip. This debug file will have a `_converted.txt` added to the name that was entered.

# Action 2b: Download SIRI GTFS real-time data

This is in an experimental state. The few sources investigated so far are deviating considerably on structure and content. At the moment this only works for MTA / New York. 
The configuration requires
- the url alike: https://bustime.mta.info/api/siri/stop-monitoring.json?key=YOUR-KEY&OperatorRef=MTA
- the selection of your configuration entity, only start/stop configured entities zre supported so-far (i.e. no local stop)

The file generated will need to be referenced in the entity un configure > realtime, alike: http://your-ha-ip/local/gtfs2/your-filename_rt.json

If you have another SIRI source, please raise a feature request [HERE](https://github.com/vingerha/gtfs2/issues)

![image](https://github.com/user-attachments/assets/cdbf0ccb-9ce7-4ed1-baf3-c3193698a462)


#### 3. Update the local stops, especially when you have tied them to a location changing person. 

**Note**: strongly recommended is to not apply an automation with high frequency as this is usually not required. Suggest to base it when person lat/lon is 'stable' for a while. You can also tie this service to a action (button)

![image](https://github.com/vingerha/gtfs2/assets/44190435/ce0137c6-6409-40c9-abc1-b62d254e9864)

#### 4. Extract departures for your start/stop configuration, covering today and tomorrow only.

The regular entity only covers up to 10 future departures to avoid overflow of the attributes length
With the service/action you can extract all departures.
By entering a time, it will only extract those that are past that time, this time cut-off applies to today's and tomorrow's slots.

**Note**: it will only show future departures, irrespective of the time entered.

**Note**: the times are in UTC.


![image](https://github.com/user-attachments/assets/dc29ec2a-67a6-4372-9bf7-1aac22c06638)

#### 5. Extract stops for your upcoming trips.

Background: if you are at a stop serving multiple transport vehicles, it may be interesting to know which trip serves what stops.
This service call allows you to etxract that information. 

**NOTE** this is an initial version, for improvements please raise a request [here](https://github.com/vingerha/gtfs2/issues)

![image](https://github.com/user-attachments/assets/09c01d43-f601-4937-8a0a-356aae130365)




