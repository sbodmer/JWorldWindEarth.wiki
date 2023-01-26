Welcome to the JWorldWindEarth wiki!

# Tutorial
## Trek layer
This layer can show and edit .gpx traces

[WWE - Trek layer.webm](https://user-images.githubusercontent.com/18146968/214389839-9a849804-758f-49d1-a270-45e71d11c685.webm)

## WMS layer
Some predefined and custom WMS server can be handled by this layer

[WWE - Layer WMS.webm](https://user-images.githubusercontent.com/18146968/214543048-85a96705-1cfb-454b-b53f-818ade02d878.webm)

# FAQ
Q: How to find the location of the local cached data ?
> Menu Help,About, the paths will be displayed

Q: Where are the logs ?
> The logs are directly written to the output console, start the main jar with the console to read the logs  
`$user>java -jar WWEarth.jar`

Q: Why does the building have no textures ?
> The buildings are "constructed" from the OpenStreetMap metadata which does not contains any textures

Q: Why does the building not load anymore ?
> The buildings are fetched from the main OpenStreetMap API server which have a download limitation per IP  
per day. Try again later. The fetched buildings are cached locally, so they will not be downloaded again next time.

Q: Why is the application written in Java ?
> Because the purpose of this application is to demonstrate the Java WorldWind SDK that Nasa provided.

Q: Why is the there no Google maps layer ?
> Google will not allow to use the maps data outside of there web javascript API, so no luck for us  
the Java developpers because javascript has nothing to do with Java.