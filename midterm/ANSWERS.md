# Midterm Assignment – Answer Sheet

**Student name:** Diptansu Roy
**Date:** 15th December, 2026

## Preparation: existing Digital Twins

### Example 1: Digital Twin North Rhine - Westphalia

**Link for access:** _URL_
https://www.dz.nrw.de/?lang=en

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The Digital Twin of North Rhine - Westphalia showcases the province in 3D along with data integrated from several departments and institutions of the provincial government. The twin has the capability of showcasing the 3D renderings along with the cadastral map, locations of public infrastructure and administrative boundaries. The base map upon which the 3D structures lies can also be changed from a variety provided by ESRI. To visualise, one can also add their 3d objects and drawings onto the digital twin. |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

### Example 2: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** 3D Digital Twin of the Innenstadt region in Cologne, Germany 

**What is your Digital Twin goal?**

This digital twin aims to help German and foreign tourists navigate and explore the central district of 'Koln-Innenstadt' in the city of Cologne, which has most of the medieval and ancient tourist attractions of the city. The digital twin will have a photo-real 3D representation of the district (mesh + building data), allowing users to easily identify and navigate the various monuments, museums, spaces and buildings in the region. Some basic information about the monuments, museums and other tourist attractions is also provided. Along with 3D representation, the twin will also incorporate near real-time temperature, air pollution and public transport timetable data via open APIs to help the user know the current temperature, weather, air quality and where the nearby bus, tram, metro and train stations are, examine their destinations and access upcoming departure times.

The combination of near real time API data and 3d representation will allow tourists to plan their outings in the district, become more aware about the monuments, know what to wear and carry based on the local temperature, weather and air quality and finally identify and access the nearest appropriate public transport stop such as the Cologne central station. Rather than consulting multiple information sources, users will be able to access relevant information within a single interactive environment. 

Existing tools each cover only part of this: Google Maps/Bing Maps show attractions as flat pins, transport in Deutsche Bahn or KVB and weather as another widget live in separate apps. They don't show what a building looks like, how far apart places are, or how weather and departure times affect what is worth visiting. The 3D view lets first-time visitors recognise landmarks and judge distances at a glance, while the live data tells them whether a visit fits before their departure.

**What questions can your Digital Twin answer?**

Q1. Which attractions are near my current position or a chosen stop, and what are they?
Q2. What is each attraction (history, construction date, significance, visiting information)?
Q3. What is the weather now (temperature, humidity, precipitation), and is it suitable for outdoor or indoor sights?
Q4. What is the air quality now?
Q5. When is the next bus, tram, metro or train from a nearby stop, where is it headed, is it delayed?
Q6. Can I fit an attraction before my departure? (multi-criteria decision, combining different items)

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| German tourists visiting Cologne (short stays) |Individuals who reside in Germany but outside Cologne or North Rhine - Westphalia, and are visiting Cologne for tourism | To easily navigate and be aware of the various places to visit in the Innenstadt district; have local weather, air quality and public transport information shown together for easy planning in German. For example, Knowing when their train leaves from the central station and that it shall rain around that time will help them decide on an indoor attraction to visit near the station before the train leaves | Good UI and UX design for simple operability, short loading times, readable text, option to view the information in German| Low: Casual users who may or may not have a Geoinformation background | Low: Casual users with high turnover rates and limited number of uses per user |
| Foreign tourists visiting Cologne (short stays) | Visitors from outside the city, e.g. a first-time visitor staying one night, with a connection to catch | To be able to have access to weather, air quality, public transport information needed by tourists (such as when does my bus leave? Will it rain today? etc.) in one convenient place and have the option to access it in English. Being able to find attractions and the next departure without reading German signs or timetables, and having terms like "Hbf" and "Gleis" explained. | A simple tool where they can explore the Innenstadt region digitally before/while visiting it whilst being aware of external factors like train delays, weather, air quality etc. Not too complicated to navigate (Simple UI and Polished UX) | Low: Tourists are casual users and may/may not possess Geo-information literacy | Low: Tourists across the world have vastly different backgrounds and will use the tool a limited number of times per user. Low domain knowledge of digital twins is expected.

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

Priority Levels:
Top: Has to be completed first. Core part of the twin
High: Important functionality, shall be completed after top priorities have been attended to
Low: Least important to the twin's functioning

R1. Navigable 3D Visualisation of the Innenstadt Region (answers Q1, Q2, Q6; Top priority): Ability to explore the Innenstadt region through a 3D representation, including browsing, rotating, zooming and navigating the urban environment. Users should be able to identify popular tourist attractions, historical monuments, museums, buildings and public spaces.
Measure: at least 10 attractions can be selected directly in the 3D view.

R2. Information about Tourist Attractions (answers Q2; High priority): Availability of basic information about individual attractions, including their names, historical background, construction dates, cultural significance and purpose. For example, information about the Cologne Cathedral and when it was built.
Measure: every attraction has the same set of information fields.

R3. Weather Information (answers Q3,Q6; High priority): Availability of near real-time weather information and weather warnings for Cologne, including current temperature (in Celsius), humidity (in %) and precipitation (in mm), refreshed at least every hour with the time of the reading shown. This is important because the weather decides whether outdoor or indoor sights are suitable, which is central to the final decision.
Measure: Weather data is refreshed at least every hour, with the time of the reading shown. Weather warnings if any are also shown.

R4. Air Quality Information (answers Q4,Q6; Low priority): Users should be able to assess local air quality through available pollution measurements and indicators (AQI Index), with time of the reading shown.
Measure: Air quality data shows the latest available reading, station name with the time of the reading.

R5. Public Transport Locations and Timetable Information (answers Q5,Q6; High priority): Ability to identify nearby bus, tram, metro and railway stations within the Innenstadt region, along with their respective routes and destinations. Users should be able to access upcoming departure times, delays and relevant service information. It is an important measure because knowing when they can leave is what limits how long a traveller can spend at an attraction.
Measure: The next departures are shown for each selected stop with departure time, with delays.

R6. Digital Twin Access in German and English (answers all questions; High priority): Option to view the information given by the digital twin in German and English, covering all interface text and attraction information. Language is important because the two user groups are defined by language, and neither can use the twin without it.
Measure: All interface text and attraction information is available in both languages.

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Attractions in the twin | Number of tourist attractions that can be selected in the twin and show their information card (R1, R2). | Count | Static (checked before release) |
| Attraction information completeness | Share of attractions where all information fields (name, history, construction date, significance) are filled in (R2). | % of attractions | Static (checked before release) |
| Current temperature | Latest air temperature measured for Cologne, with the time of the reading (R3). | °C | Hourly |
| Current humidity | Latest relative humidity for Cologne, with the time of the reading (R3). | % | Hourly |
| Current precipitation | Latest precipitation amount for Cologne, with the time of the reading (R3). | mm | Hourly |
| Air quality index | Latest air quality reading from the nearest measuring station, with the station name and time of the reading (R4). | AQI index value | Hourly (latest available reading) |
| Upcoming departures per stop | Next departures from a selected bus, tram, metro or train stop, with their destinations and delays (R5). | Departure time and destination | Updated on each stop selection |
| Available languages | Share of text available in both German and English (R6). | % of text items | Static (checked before release) |


## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| 3D textured mesh of Köln Innenstadt | Photo-real 3D visualisation (R1) | Yes | Open data. Licence: Geobasis NRW open data licence [check the dataset metadata, likely Datenlizenz Deutschland Zero 2.0]. May be shared and redistributed. | Geobasis NRW: https://www.opengeodata.nrw.de/produkte/geobasis/lusat/akt/3dmesh/3dmesh/ | Download the tiles covering Innenstadt, then convert to a web format such as 3D Tiles |
| 3D LoD2 building data of Innenstadt | Building outlines and IDs, so attractions can be selected and highlighted in the 3D view (R1, R2) | Yes | Open data. Licence: Geobasis NRW, any use without conditions. May be shared. | Geobasis NRW: https://www.opengeodata.nrw.de/produkte/geobasis/3dg/lod2_gml/lod2_gml/ | Download the 1 km CityGML tiles covering Innenstadt, then clip to the district boundary |
| Innenstadt district boundary | Limits the model and data to the study area (R1) | Yes | Open data. Licence: [check the dataset page]. Attribution required. | City of Cologne open data (Stadtbezirke, shapefile, UTM 32N), via Open.NRW: https://ckan.open.nrw.de/dataset/stadtbezirke-koln-k | Download the shapefile and select the Innenstadt polygon in GIS software |
| Attraction names, locations and descriptions (history, construction date, significance) | Attraction cards (R2) | Yes | Open data. Wikidata is CC0, Wikipedia text is CC BY-SA 4.0 | Wikidata and Wikipedia: https://www.wikidata.org| Choose about 10 attractions, then collect the fields from these sources into one GeoJSON file, and write short descriptions in German and English |
| Public transport stops of Köln | Show stops in the 3D view (R5) | Yes | Open data. Based on DELFI GTFS, licence CC BY 4.0 [check]. May be shared with attribution. | DELFI, via InfraNode: https://infranode.dev/en/api/getCityTransit/ | API call (JSON), filtered to stops inside Innenstadt |
| Live departures, destinations and delays per stop | Next departures (R5) | Partly: live data for the central station, per-stop coverage to be checked | Open data. Source DB Timetables, GTFS-RT and transit associations. Licence CC BY 4.0 or association-specific [check per source]. | InfraNode: https://infranode.dev/en/data/public-transport-api/ | API call (JSON). If live data is unavailable for a stop, show scheduled departures |
| Hourly weather (temperature, humidity, precipitation) | Current weather (R3) | Yes | Open data. Source DWD, via Bright Sky. DWD open data licence [check], attribution required. May be shared. | InfraNode: https://infranode.dev/en/data/weather-api/ | API call (JSON), refreshed hourly |
| Hourly weather warnings for Köln | Show official warnings (R3) | Yes | Open data. Source DWD, licence [check], attribution required. | InfraNode: https://infranode.dev/en/data/weather-warnings-api/ | API call (JSON), refreshed hourly |
| Air quality for Cologne | Current air quality (R4) | Yes | Open data. Source Umweltbundesamt (UBA). Licence [check], attribution required. | InfraNode: https://infranode.dev/en/data/air-quality-api/ | API call (JSON), latest reading with station and time |



## 3. Process and Analysis

### 3.1 How can the data interact with each other?

All the data is linked through location or time. The attraction data and the LoD2 buildings are joined together. Each attraction's coordinates are matched to the building data that contains them, so the building ID can be used to highlight and select it in the 3D view and to show its information card (R1, R2). The photo-textured mesh is the visual layer, and the LoD2 buildings provide the identifiers and outlines.

Public transport stops and attractions are linked by distance: for a selected stop, the attractions within walking distance are found, and the stop's next departures are shown next to them (R5). The current weather and weather warnings are linked to the attractions by their type so that users can see which places suit the conditions (R3). Air quality is shown as a separate city-level indicator to determine whether users have to wear a mask etc (R4).

Together, the stop's next departure, the distance to an attraction and the current weather let a user judge whether a visit fits before they leave. All live data carries a timestamp, so that users can see how recent each reading is.

### 3.2 How can you process the data?

1. **Prepare the 3D data:** Download the mesh and LoD2 tiles that cover Innenstadt, clip them to the district boundary, and convert them to a web format (3D Tiles) to display in the browser
2. **Build the attraction dataset:** Choose about 10 attractions, collect their coordinates and descriptions, write them in German and English, and store them in one GeoJSON file. Each attraction is linked to its LoD2 building ID.
3. **Prepare the stops:** Download the public transport stops and keep only those inside the Innenstadt boundary.
4. **Fetch live data:** Weather, warnings, air quality and departures are taken from the APIs when user requests and at regular intervals (hourly for weather and air quality, and on each stop selection for departures). Each response is reduced to the fields the interface needs, with its timestamp.
5. **Handle missing data:** if a live source fails, the twin shows the last reading with its time, or scheduled departures.
6. **Translate:** all interface text and attraction descriptions are stored in German and English files, and the interface switches between them.
7. **Show results:** The 3D scene, attraction cards, transport, weather and air quality data are drawn in one web page.

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _Processing or visualization step_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/ui-mockup.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Your answer here._

**What are the expected outcomes?**

_Your answer here._
