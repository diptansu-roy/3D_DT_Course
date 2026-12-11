# Midterm Assignment – Answer Sheet

**Student name:** Diptansu Roy
**Date:** 15th December, 2026

## Preparation: existing Digital Twins

### Example 1: Digital Twin North Rhine - Westphalia

**Link for access:**
https://www.dz.nrw.de/?lang=en

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The Digital Twin of North Rhine - Westphalia showcases the province in 3D along with data integrated from several departments and institutions of the provincial government. The twin has the capability of showcasing the 3D renderings along with the cadastral map, locations of public infrastructure and administrative boundaries. The base map upon which the 3D structures lies can also be changed from a variety provided by ESRI. To visualise, one can also add their 3d objects and drawings onto the digital twin. |
| What questions can it answer? | It can show which buildings and infrastructure are in a chosen area and how high or steep the ground is along a line. It can also show which roads and water sources are near a forest fire. It can be used by researchers, emergency services and a common citizen. |
| What is positive? | It is free and covers all of NRW. It uses official open data, so the data can be trusted and is updated regularly. It is easy to use without GIS knowledge. Other organisations can build their own twins on top of it. Users can also add their own 3D objects and drawings. |
| What would you have done differently? | I would explain the goals and target users more clearly on the portal. I would also publish how many people use it. I would add more uses for ordinary people, such as tourism, transportation lines, weather etc. |
| Who are the target audience and stakeholders? | The audience is researchers, common users, emergency services and city and state administrations. The stakeholders are the NRW Ministry of the Interior, IT.NRW and con terra, and Geobasis NRW. |
| How are outcomes measured? | No measures or user numbers are published. The outcomes can be judged by the goals of the project: whether all of NRW is covered, whether the 3D data is updated regularly, whether people without GIS knowledge can use it, and whether emergency services can make situation pictures quickly. |

### Example 2: 3D City Model of Sofia

**Link for access:** 

https://citylab.gate-ai.eu/3d-city-model/

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The Digital Twin of Sofia shows the city in 3D together with air quality, heat and energy data. the city officials can test urban processes before applying them in the real city. The user can switch on air quality zones, a pollutant map with a time slider, shadows by date and time, heat maps for 2024 and 2074, and live air quality sensors. The 3D buildings can also be coloured by height, walkability, energy use, electricity and heating demand, or building class. A story guide walks the user through the model. |
| What questions can it answer? | It can show how air pollution changes across the city and over time, and what the air quality sensors measure. It can show where the low emission zone and the heat islands are, now and in 2074. It can show how shadows fall on buildings at a chosen date and time. It can also show which buildings are tall, which areas are walkable, and where energy, electricity and heating demand is high. |
| What is positive? | It combines air quality, heat, shadows and building data in one 3D view. The layers are easy to switch on and off. The time slider shows change over time, and the story guide helps new users. The sensors can be filtered by source and size, which makes them easier to read. |
| What would you have done differently? | I would state the goal and target users on the page. I would explain terms like WBGT, UHI, LTB and UTB, and show where the data comes from and how often it is updated. |
| Who are the target audience and stakeholders? | The audience is city officials and planners, and later citizens, businesses and researchers. The stakeholders are the GATE Institute, Sofia Municipality and Sofiaplan. |
| How are outcomes measured? | The outcomes can be judged by whether these layers work and are kept up to date, for example the pollutant map and the live sensor readings. I would have added the number of users, how often the sensor data is updated, and feedback from city officials on whether the twin helps their planning. |

## 1. Decision Making

### 1.1 Your study case

**Study case:** 3D Digital Twin of the Innenstadt region in Cologne, Germany 

**What is your Digital Twin goal?**

This digital twin aims to help German and foreign tourists navigate and explore the central district of 'Koln-Innenstadt' in the city of Cologne, which has most of the medieval and ancient tourist attractions of the city. The digital twin will have a photo-real 3D representation of the district (mesh + building data), allowing users to easily identify and navigate the various monuments, museums, spaces and buildings in the region. Some basic information about the monuments, museums and other tourist attractions is also provided. Along with 3D representation, the twin will also incorporate near real-time weather and public transport timetable data via open APIs to help the user know the current temperature, humidity and where the nearby bus, tram, metro and train stations are, examine their destinations and access upcoming departure times.

The combination of near real time API data and 3d representation will allow tourists to plan their outings in the district, become more aware about the monuments, know what to wear and carry based on the local temperature, weather and finally identify and access the nearest appropriate public transport stop such as the Cologne central station. Rather than consulting multiple information sources, users will be able to access relevant information within a single interactive environment. 

Existing tools each cover only part of this: Google Maps/Bing Maps show attractions as flat pins, transport in Deutsche Bahn or KVB and weather as another widget live in separate apps. They don't show what a building looks like, how far apart places are, or how weather and departure times affect what is worth visiting. The 3D view lets first-time visitors recognise landmarks and judge distances at a glance, while the live data tells them whether a visit fits before their departure.

**Why this area:** The Innenstadt district is the part of Cologne most tourists visit. It has the Cathedral, the Old Town and the central station, so attractions and public transport are close together. The 3D data (textured mesh and LoD2 buildings) is open and available for it, and one district is a realistic size for a quartile long project.

**The user and the decision:** The user is a tourist on a short stay, for example someone who has a few hours before their train leaves. The twin supports one multi-criteria decision: "In this weather, can I visit this attraction now, and still catch my train?"

**What questions can your Digital Twin answer?**

Q1. Which attractions are near my current position or a chosen stop, and what are they?

Q2. What is each attraction (history, construction date, significance)?

Q3. What is the weather now (temperature, humidity, precipitation), and is it suitable for outdoor or indoor sights?

Q4. When is the next bus, tram, metro or train from a nearby stop, where is it headed, is it delayed?

Q5. Can I visit an attraction before my departure? (multi-criteria decision, combining different items)


**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| German tourists visiting Cologne (short stays) |Individuals who reside in Germany but outside Cologne or North Rhine - Westphalia, and are visiting Cologne for tourism | To easily navigate and be aware of the various places to visit in the Innenstadt district; have local weather and public transport information shown together for easy planning in German. For example, knowing when their train leaves from the central station and that it shall rain around that time will help them decide on an indoor attraction to visit near the station before the train leaves | Good UI and UX design for simple operability, short loading times, readable text, option to view the information in German| Low: Casual users who may or may not have a Geoinformation background | Low: Casual users with high turnover rates and limited number of uses per user |
| Foreign tourists visiting Cologne (short stays) | Visitors from outside the city, e.g. a first-time visitor staying one night, with a connection to catch | To be able to have access to weather, public transport information needed by tourists (such as when does my bus leave? Will it rain today? etc.) in one convenient place and have the option to access it in English. Being able to find attractions and the next departure without reading German signs or timetables, and having terms like "Hbf" and "Gleis" explained. | A simple tool where they can explore the Innenstadt region digitally before/while visiting it whilst being aware of external factors like train delays, weather etc. Not too complicated to navigate (Simple UI and Polished UX) | Low: Tourists are casual users and may/may not possess Geo-information literacy | Low: Tourists across the world have vastly different backgrounds and will use the tool a limited number of times per user. Low domain knowledge of digital twins is expected.

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

Priority Levels:

Top: Has to be completed first. Core part of the twin

High: Important functionality, shall be completed after top priorities have been attended to

R1. Navigable 3D Visualisation of the Innenstadt Region (answers Q1, Q2, Q5; Top priority): Ability to explore the Innenstadt region through a 3D representation, including browsing, rotating, zooming and navigating the urban environment. Users should be able to identify popular tourist attractions, historical monuments, museums, buildings and public spaces.
Measure: At least 10 attractions are marked on the map and listed in a side panel.

R2. Information about Tourist Attractions (answers Q2; High priority): Availability of basic information about individual attractions, including their names, historical background, construction dates, cultural significance and purpose. For example, information about the Cologne Cathedral and when it was built.
Measure: Every attraction has the same set of information fields. The information is shown as cards in a side list that users can scroll and browse.

R3. Weather Information (answers Q3,Q5; High priority): Availability of near real-time weather information for Cologne, including current temperature (in Celsius), humidity (in %) and precipitation (in mm), refreshed at least every hour with the time of the reading shown. This is important because the weather helps the tourists decide what to wear and carry, and whether to go out now.
Measure: Weather data is refreshed at least every hour, with the time of the reading shown. 

R4. Public Transport Locations and Timetable Information (answers Q4, Q5; High priority): Ability to identify nearby bus, tram, metro and railway stations within the Innenstadt region, along with their respective routes and destinations. Users should be able to access upcoming departure times, delays and relevant service information. It is important because knowing when they can leave is what limits how long a traveller can spend at an attraction.
Measure: The next departures are shown for each selected stop. Trains show time, destination, delay and platform. Bus, tram and metro show scheduled time and destination.

R5. Digital Twin Access in German and English (answers all questions; High priority): Option to view the information given by the digital twin in German and English, covering all interface text and attraction information. Language is important because the two user groups are defined by language, and neither can use the twin without it.
Measure: All interface text and attraction information is available in both languages.

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Attractions in the twin | Number of tourist attractions that are marked on the map and listed with an information card in the side panel (R1, R2). Target: at least 10. | Count | Static (checked before release) |
| Attraction information completeness | Share of attractions where all information fields (name, history, construction date, significance) are filled in (R2). Target: 75% | % of attractions | Static (checked before release) |
| Current temperature | Latest air temperature measured for Cologne, with the time of the reading (R3). | °C | Hourly |
| Current humidity | Latest relative humidity for Cologne, with the time of the reading (R3). | % | Hourly |
| Current precipitation | Latest precipitation amount for Cologne, with the time of the reading (R3). | mm | Hourly |
| Upcoming departures per stop | Next departures from a selected bus, tram, metro or train stop, with their destinations and delays (R4). | Departure time and destination | Updated on each stop selection |
| Available languages | Share of text available in both German and English (R5). Target: 100% | % of text items | Static (checked before release) |


## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| 3D textured mesh of Cologne Innenstadt (SLPK file) | Photo-real 3D visualisation (R1) | Yes | Open data. Geobasis NRW provides this data under the Data License Germany - Zero - Version 2.0 ; any use is permitted without restrictions or conditions. | Geobasis NRW: https://www.opengeodata.nrw.de/produkte/geobasis/lusat/akt/3dmesh/3dmesh/ | Download, clip to boundary and run locally|
| 3D LoD2 building data of Innenstadt (CityGML file) | Building outlines and ID, so the 3D mesh sits on it and the labels attach to something in the 3D view (R1, R2) | Yes | Open data. Licence: Geobasis NRW provides this data under the Data License Germany - Zero - Version 2.0 ; any use is permitted without restrictions or conditions. | Geobasis NRW: https://www.opengeodata.nrw.de/produkte/geobasis/3dg/lod2_gml/lod2_gml/ | Download the 1 km CityGML tiles covering Innenstadt, then clip to the district boundary |
| Innenstadt district boundary (.shp file) | Limits the model and data to the study area (R1) | Yes | Open data. Licence: Data License Germany – Zero – Version 2.0 Any use is permitted without restrictions or conditions.| City of Cologne open data (Stadtbezirke, shapefile, UTM 32N), via Open.NRW: https://ckan.open.nrw.de/dataset/stadtbezirke-koln-k | Download the shapefile and select the Innenstadt polygon in GIS software |
| Attraction names, locations and descriptions | Attraction cards (R2) | Yes | Open data. Licence: Wikidata is CC0, Wikipedia text is CC BY-SA 4.0 | Wikidata and Wikipedia: https://www.wikidata.org and https://www.wikipedia.org/| Choose about 10 attractions and collect the facts into one GeoJSON file. Write short descriptions in German and English with text from both websites. |
| Rail stations of Cologne | Identify the rail stations in Innenstadt and link each to its departure (R4) | Yes | Open data. Source Deutsche Bahn StaDa, licence CC BY 4.0. May be shared with attribution. | DB StaDa, via InfraNode: https://infranode.dev/en/api/getCityStations/ | API call (JSON)|
| Live train departures: Time, destination, delay, platform | Next trains at each rail station (R4) | Yes | Open data. Source DB Timetables, licence CC BY 4.0. May be shared with attribution. | DB Timetables, via InfraNode: https://infranode.dev/en/api/getStationDepartures/ | API call (JSON) |
| Public transport stops of Cologne (bus, tram, metro) | Show stops as markers in visualisation (R4) | Yes | Open data. Source DELFI GTFS, licence CC BY 4.0, attribution "DELFI e.V.". May be shared with attribution. | DELFI, via InfraNode: https://infranode.dev/en/api/getCityTransit/ | API call (JSON) |
| Scheduled departure times and destinations for bus, tram and metro | Show the next departure time and destination at each stop (R4) | Yes | Open data. Source VRS timetable (GTFS), licence CC BY 4.0, credit VRS. May be shared with attribution. | VRS, via Offene Daten Köln: https://offenedaten-koeln.de/dataset/vrs-verkehrsdaten-gtfs | Download the GTFS zip, reduce it to Innenstadt stops with a script |
| Hourly weather (temperature, humidity, precipitation) | Current weather (R3) | Yes | License: DL-DE BY 2.0. Source, license URL and timestamp are included in every API response in the meta and attribution block.| InfraNode: https://infranode.dev/en/data/weather-api/ | API call (JSON), refreshed hourly |

**Large data access**: Large files not uploadable to github shall be shared via GoogleDrive.

### 2.2 Architecture

Architecture for project:
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/architecture%20for%20midterm.png


**Why this architecture:**
The Digital Twin is built as a simple local system, prepared files, locally hosted and one web page. The 3D data is used as Geobasis NRW publishes it (SLPK, I3S) and is served by a local I3S server, so no conversion is needed. The attractions, stops and scheduled timetable are small files that I prepare once with QGIS and Python, and live train and weather data are requested when needed from one keyless API. This fits the user, a tourist who needs one interactive page, and the project, which covers one district and has a time constraint. A database with a server (for example PostGIS with an OGC API) would allow queries and sharing, but it needs more setup and my data is small and mostly read-only. A fully server based web service would be easier to reach for others, but it needs hosting and accounts, and I decided to keep the twin local for the prototype.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

All the data is linked through location or time. Each attraction is linked to its LoD2 building by the building ID stored in the attraction file. The building is labelled on the map, and the same ID connects it to its card in the side list, so selecting either one highlights the other (R1, R2). The photo-textured mesh is the visual layer, and the LoD2 buildings provide the identifiers and outlines.

Public transport stops and attractions are linked by distance: for a selected stop, the attractions within walking distance are found, and the stop's next departures are shown next to them (R4). Rail stations are linked to their live train departures by the station number, and bus, tram and metro stops are linked to the scheduled timetable. The current weather is linked to the attractions by their type so that users can see which places suit the conditions (R3).

Together, the stop's next departure, the distance to an attraction and the current weather let a user judge whether a visit fits before they leave. All live data carries a timestamp, so that users can see how recent each reading is. Bus, tram and metro times are marked as scheduled, and train times as live.

### 3.2 How can you process the data?

1. Prepare the 3D data: Download the mesh and LoD2 scene layer packages (SLPK, I3S) for Innenstadt and display them locally with an I3S server.
2. Build the attraction dataset: Choose about 10 attractions and collect their name, coordinates, history, construction date and significance. Write the descriptions in German and English and incorporate it into the website.
3. Label the attractions: Draw each attraction's name as a label on the 3D map at its coordinates. 
4. Prepare the stops: Download the bus, tram, metro and rail stops and keep only those inside the Innenstadt boundary in a GeoJSON.
5. Prepare the scheduled timetable: Reduce the VRS timetable to the Innenstadt stops with a Python script, giving the scheduled departure time and destination for bus, tram and metro.
6. Fetch live data: Train departures (time, destination, delay and platform where available) are requested from the API when a station is selected, and weather is requested hourly. Each response is reduced to the fields the interface needs, with its timestamp.
7. Handle missing data: If a live source fails, the twin shows the last reading with its time.
8. Translate: All interface text and attraction descriptions are stored in German and English files, and the interface switches between them.
9. Show results: The 3D scene with the attraction labels, a separate scrollable list of attraction cards, the stops, departures and weather are drawn in one web page, which runs locally.

**3D representation:** 
The twin uses two 3D layers. The main layer is a photorealistic textured mesh, which looks like the buildings, real streets, facades and the monuments. It has very high detail and is appealing for tourists, who need to recognise landmarks. The mesh is one surface without separate buildings, so it does not have an LoD level. The second layer is LoD2 building data, which has the shape, roof form and height of each building as a separate object. It is a simple and open model that can be used with the mesh for labelling and works as a fallback if the mesh does not load. A higher level of detail (LoD3) or building interiors are not needed, because tourists only need to see and recognise the buildings from outside, and this data is not open for the area. LoD 1 is too low for a digital twin focused on visuals for tourists. The government of North Rhine-Westphalia offers LoD 2 level building data to use without any hinderances, further adding to the decision to use LoD2.

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin.

Flowchart of the Digital Twin:

https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/flowchart%20for%20midterm.png

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| 1. Prepare the 3D data | Download the textured mesh and LoD2 building scene layer packages (SLPK, I3S) for Innenstadt. Local streaming through the computer. | I3S server (loaders.gl, Node.js) | A browser cannot read SLPK files directly, and a local server is simple to set up. It is simple to do and there is a time constraint. |
| 2. Build the attraction dataset | Choose about 10 attractions. Collect name, coordinates, history, construction date and significance, write the descriptions in German and English, and store everything in one GeoJSON file. | Wikidata, Wikipedia, GeoJSON | Both sources have open licences, and a GeoJSON file can be read by the web page directly. |
| 3. Label the attractions | Draw each attraction's name as a label on the 3D map at its coordinates. | CesiumJS labels | Labels need no link between attractions and building data, and with about 10 attractions a manual check is quick. |
| 4. Prepare the stops | Download the bus, tram, metro and rail stops, keep only those inside the Innenstadt boundary, and save them as GeoJSON for the web page and as a GeoPackage for storage. | QGIS, Python script | The web page reads GeoJSON, and the GeoPackage is a single file that is easy to store and submit. |
| 5. Prepare the scheduled timetable | Reduce the VRS timetable to the Innenstadt stops, giving the scheduled departure time and destination for bus, tram and metro. | Python| The live API does not give departure times for these modes, and the reduced file is small enough for the browser. A single script is simple to run.|
| 6. Fetch live data | Request train departures (time, destination, delay, platform where available) when a station is selected, and weather every hour. Reduce each response to the fields the interface needs and keep its timestamp. | JavaScript in the browser, InfraNode API | One keyless service returns JSON with source, licence and time in every response, so no extra accounts or keys are needed. |
| 7. Handle missing data | If a live source fails, show the last reading with its time. | JavaScript | Users can see how old a value is instead of an empty panel. |
| 8. Translate | Keep all interface text and attraction descriptions in German and English files, and switch between them with a button. | JSON files, JavaScript | Simple application |
| 9. Show the results | Draw the 3D scene with the attraction labels, a separate scrollable list of attraction cards, the stops, departures and weather in one web page. The page and data are stored in my computer. | CesiumJS, HTML and JavaScript, Python | CesiumJS is free and runs in the browser, so the twin is interactive without installing anything.|

### 3.5 Work plan

| Week | Tasks | Risk and fallback |
| --- | --- | --- |
| 1 (17–23 Dec) | Set up the GitHub folders. Download the mesh and LoD2 files. Start the I3S server and load the layers in CesiumJS. | The I3S layers do not load in CesiumJS. Fallback: use the ArcGIS Maps SDK for JavaScript scene layer, or show only LoD2 buildings |
| 2 (24–30 Dec) | Finish the 3D scene: clip to the Innenstadt, test navigation and take screenshots. Start the attraction file (small part): choose about 10 attractions and collect their facts in English. | The German text or the German/English switch does not work. Fallback: do the twin in English only |
| 3 (31 Dec–6 Jan) | Translate the attraction texts into German with a translation tool and check them. Draw the name labels on the 3D scene. Prepare the stops, run the Python script on the VRS timetable, and show the stops as markers. | The VRS file is large or has a different structure. Fallback: use only a few lines and stops |
| 4 (7–13 Jan) | Add the live train departures and weather, the timestamp and the missing-data handling. Add the attraction list, scheduled departures and the German/English switch. | The live API fails, or a field such as platform or precipitation is missing. Fallback: show the last reading, or a saved example response, and mark the field as not available |
| 5–6 (14–29 Jan) | Test the whole page, fix bugs, record the demo video and prepare the presentation (22 Jan). | Late bugs. Fallback: show the finished parts and document what is missing |

Commiting to GHithub whenever I make progress. Taking screenshots while building, so that the final documentation can be written from them.

## 4. Insights

### 4.1 UI mockup

UI mockup of the Digital Twin

https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/UI%20mockup%20demo%202.png

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The tourist opens the Digital Twin in a web browser. It runs locally but is interactive. The user can pan, zoom and rotate the 3D model of Köln-Innenstadt. Attractions appear as name labels on the model, and a scrollable list of attraction cards beside it gives more information. The user compares labels and cards by hand. Selecting a stop shows its departures: live time, destination, delay and platform for trains, and scheduled time and destination for bus, tram and metro. The weather is shown on the page, and the user can switch between German and English.


**What are the expected outcomes?**

The tourist gets one place to see the main attractions, the current weather and the nearby public transport departures, instead of using several separate websites. At least 10 attractions are labelled on the map and described in German and English. Live data is shown with its timestamp, and if a source fails, the last reading is shown with its time. The result is a working local prototype that combines open data into one tourist-oriented Digital Twin.

## 5. References

Biljecki, F., Ledoux, H., & Stoter, J. (2016). An improved LOD specification for 3D building models. *Computers, Environment and Urban Systems, 59*, 25–37.

Butler, H., Daly, M., Doyle, A., Gillies, S., Hagen, S., & Schaub, T. (2016). *The GeoJSON format* (RFC 7946). Internet Engineering Task Force. https://doi.org/10.17487/RFC7946

DELFI e.V. (n.d.). *DELFI GTFS public transport stops* [Data set]. InfraNode. https://infranode.dev/en/api/getCityTransit/

Deutsche Bahn. (n.d.-a). *StaDa station data* [Data set]. InfraNode. https://infranode.dev/en/api/getCityStations/

Deutsche Bahn. (n.d.-b). *Timetables: Station departures* [Data set]. InfraNode. https://infranode.dev/en/api/getStationDepartures/

Deutscher Wetterdienst. (n.d.). *Hourly weather data* [Data set]. InfraNode. https://infranode.dev/en/data/weather-api/

Elsner, C. (2025, September 5). *3D-Mesh – Geobasisdaten als Datengrundlage für Digitale Zwillinge* [Conference presentation]. Tag der Geoinformation, Potsdam, Germany. https://geobasis-bb.de/sixcms/media.php/9/TdG_2025_03_Digitale-Zwillinge_Elsner-NRW.pdf

GATE Institute. (n.d.). *3D city model of Sofia* [Web application]. City Lab. Retrieved December 10, 2026, from https://citylab.gate-ai.eu/3d-city-model/

Geobasis NRW. (n.d.-a). *3D-Mesh* [Data set]. OpenGeodata.NRW. https://www.opengeodata.nrw.de/produkte/geobasis/lusat/akt/3dmesh/3dmesh/

Geobasis NRW. (n.d.-b). *3D-Gebäudemodelle LoD2 (CityGML)* [Data set]. OpenGeodata.NRW. https://www.opengeodata.nrw.de/produkte/geobasis/3dg/lod2_gml/lod2_gml/

InfraNode. (n.d.-a). *Public transport API*. Retrieved December 10, 2026, from https://infranode.dev/en/data/public-transport-api/

InfraNode. (n.d.-b). *Weather API*. Retrieved December 10, 2026, from https://infranode.dev/en/data/weather-api/

Ministerium des Innern des Landes Nordrhein-Westfalen. (n.d.). *Digital Twin NRW*. Retrieved December 10, 2026, from https://www.dz.nrw.de/?lang=en

Sandmann, S. (2024, June 5). *Digitale Zwillinge in NRW* [Presentation]. Ministerium des Innern des Landes Nordrhein-Westfalen. https://www.geosn.sachsen.de/download/05%20Aktuelles_Veranstaltungen/05_Stefan_Sandmann_NRW_Digitale_Zwillinge_in_NRW.pdf

Stadt Köln. (n.d.). *Stadtbezirke Köln* [Data set]. Open.NRW. https://ckan.open.nrw.de/dataset/stadtbezirke-koln-k

Vassilev, V., Sowinski-Mydlarz, V., Mariyanayagam, D., Petrova-Antonova, D., Marinov, E., Hristov, P. O., Bali, T., Radu, S., Nakarmi, S., & Rabka, M. (n.d.). *Towards first urban data space in Bulgaria* [Manuscript]. London Metropolitan University Repository. https://repository.londonmet.ac.uk/7856/1/VV-32-Towards%20First%20Urban%20Data%20Space%20in%20Bulgaria.pdf

Verkehrsverbund Rhein-Sieg. (n.d.). *VRS Verkehrsdaten (GTFS)* [Data set]. Offene Daten Köln. https://offenedaten-koeln.de/dataset/vrs-verkehrsdaten-gtfs

Wikidata. (n.d.). https://www.wikidata.org

Wikipedia. (n.d.). https://www.wikipedia.org

Yovchev, E. (2020, November 3). Everything you need to know about the first city digital twin in Bulgaria. *Trending Topics*. https://www.trendingtopics.eu/everything-you-need-to-know-about-the-first-digital-twin-in-bulgaria/
