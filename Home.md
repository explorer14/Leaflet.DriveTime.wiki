### Welcome to the Leaflet.DriveTime wiki!

This plugin uses Mapbox Directions API to generate a polygon that represents the area that can be reached within a certain drive time in minutes. At the moment, it only supports driving distances and times and does not visualise the drive time routes on the map. May be in the future versions. :)

### Usage
The plugin exposes a `DriveTime` object that can be used as shown below:

`DriveTime.GetDriveTimePolygon(eventInvoker.latlng, driveTimeInMinutes, function (driveTimePolygonGeoJSON) 
{`                
    `L.mapbox.featureLayer().setGeoJSON(driveTimePolygonGeoJSON).addTo(mapBoxMap);                    `                
`});`

For e.g. I can click on a Mapbox map (which uses Leaflet map internally) to establish the origin point and read the drive time input from a text field on the page like so:

`$(document).ready(function () {`
        `L.mapbox.accessToken = '<Your own API key>';`
        `mapBoxMap = L.mapbox.map('map', 'mapbox.streets', { preferCanvas: true });`

        `mapBoxMap.on('click', function (eventInvoker) {`
            `var driveTimeInMinutes = parseInt($("#driveTime").val());`

            `if (driveTimeInMinutes > 0) {                `
                `DriveTime.GetDriveTimePolygon(eventInvoker.latlng, driveTimeInMinutes, function (driveTimePolygonGeoJSON) {`
                    `L.mapbox.featureLayer().setGeoJSON(driveTimePolygonGeoJSON).addTo(mapBoxMap);                    `
                `});`
            `}`
        `});`
    `});`

`<input id="driveTime" type="text" style="margin-top:8px" placeholder="Drive Time in minutes..." />`
`<div id="map" style="height:100%; position: relative;"></div>`

### Sample Screenshot 
A 5 minute drive time from the center of the polygon.
![sample drive time](https://github.com/explorer14/Leaflet.DriveTime/blob/master/sample%20drive%20time.png)