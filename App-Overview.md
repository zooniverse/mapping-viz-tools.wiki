The app is made of three pages.

1. Homepage: Landing page, region selection (only one to start - Falklands)

2. Region Overview Page: Shows map of region upon which the user can draw a rectangle to select an area to examine in greater detail.

<img src="images/RegionOverview.png" width="400" />

3. Map Detail Page: Shows map of selected region with Floating Forests kelp annotations overlaid.  A slider allows user to view kelp regions as function of time (subselection of subjects based on date).  Plots display trends of kelp area and temperature as a function of time.  Individual subjects are display in a menu and represented as markers on the map (when enabled); subject metadata can be displayed for each by clicking on either the map marker or subject thumbnail in menu.

<img src="images/MapDetail.png" width="400" />


## Infrastructure

The front end application is written in javascript, which communicates with a Postgresql database via an Azure Functions service.

The database requirements are minimal for the project: a `subjects` table and ancillary data tables (e.g., `temperatures`). As a result, a minimal serverless backend option was sought to keep the tech stack lean.  Given the recent migration to Microsoft Azure as the Zooniverse's cloud computing provider, Azure Functions was selected as the service for the app to interface with a centrally-hosted (via zooniverse-staging and zooniverse-production) DB also on Azure.

Another key element of the project: the use of a Zooniverse-hosted map tile service, [Zoomapper](https://github.com/zooniverse/zoomapper), to host base layers and custom tilesets for use in this project (and other projects).