# Overview

A train station often shows up in GTFS data as many stops, as they often have multiple IDs for bus, tram, train, metro, etc. GTFS2 offers a route creation method that helps you pick the origin and destination by using names instead of selecting from a potentially confusing set of stops. GTFS2 searches the database for matching strings and finds a route between stations.

See [02: Adding a route](https://github.com/vingerha/gtfs2/wiki/02:-Adding-a-route) for the common steps to add a route.

# Entering origin, destination, and name

![image](https://github.com/vingerha/gtfs2/assets/44190435/c9d1b0be-dc42-403b-aa76-5426b5f6f40d)

Enter the names of the origin and destination, and give the route a name.

> [!IMPORTANT]
> The search using in this method of adding a route uses string matching. That means you should watch out for typos and other spelling challenges like: ü vs. ue (Germany)

> [!IMPORTANT]
> It may be tricky to find the names for your stations. For example, if you use 'Amsterdam' as in above example, it would use all other stations with 'Amsterdam' in their name, the main station is called "Amsterdam Centraal". After you created your entity you should verify the actual stations in use by the created route, and redo this process if they are incorrect:
> ![image](https://github.com/vingerha/gtfs2/assets/44190435/b5fb206d-d375-40aa-aea9-7bdd1936bb85)
