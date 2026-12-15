# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Diptansu Roy
**Date:** 15th December, 2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [X] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing existing data from AHN and 3DBAG

**Result**

![Exercise A1 result]
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Error%20in%20Blender%20ex1.jpeg
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Digital%20Surface%20Model%20campus%20ex1.png
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/R_34Fn2%20modified%20ex1.png.aux.xml
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/campus%20buildings%20ex1.mtl
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/campus%20buildings%20ex1.obj

**Reflection**

- **What did you do?**

In the first exercise, I downloaded AHN height data (Digital Surface Model) and 3d building data for the University of Twente Campus area and prepared the files to be visualised in Twinmotion.

After selecting the correct tiles and downloading AHN data, I processed it in TerraSculptor where I rescaled and cropped the DSM to the university campus area, compressed the image to reduce variability of height and resampled it to be used with Unreal Engine (Twinmotion). 

For the 3D building data, i downloaded it from two different tiles as the campus is not fully covered by a single one. I chose to use the LOD 2.2 model for processing as I have good computing power. In Blender, I combined both the obj files, changed their orientation to North and made sure that each object can be separated individually later on (by using loose parts tool). Finally, I exported the output as another obj file.

- **What did you struggle with, and how did you solve it?**

I was having quite a lot of trouble when fixing the orientation of the 3d bag data in Blender. Setting X,Y,Z coordinates to 0 would lead to a weird artifacting and distorted lines were created. A few of my peers were also facing this problem but none of us could understand why. After restarting blender 2-3 times, the problem went away.

- **How useful is it for your own digital twin? Will you use it in your final?**

My Cologne twin uses NRW data instead of AHN and 3DBAG, but the steps are the same: download the LoD2 tiles that cover the Innenstadt, combine them, clip them to the district boundary and check that the coordinates line up. I will not use AHN or Twinmotion, but yes I will use this workflow in my final.

### Exercise A2: Making a 2D building plot in QGIS and exporting it to Blender

**Result**

![Exercise A2 result]
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Blender%20output%20Ex%202.PNG
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Difference%20Export.rar
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/QGIS%20output%20Ex%202.PNG
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Water%20export.rar
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/carre.rar


**Reflection**

- **What did you do?**
In this exercise, I created the 2D plot of a new builiding (with exteriors) from scratch in QGIS which I then exported to Blender where I corrected some of the geometries of the water and the building. The plot was edited in a way that the water outlet we created could be separated from the building and the inner water pool could also be disjointed from the actual building. 
- **What did you struggle with, and how did you solve it?**
Since I am quite a novice in working with Blender, I struggled a little when removing the building's faces from the water pool in between. I was also having trouble using the 'Knife Project tool to cut through the section of the building where the water had to pass through. Blender kept on giving me the prompt of 'No other selected objects have wire or boundary edges to use for projection'. To solve both these problems, I carefully went through the steps again and tried to deselect and select the faces I wanted to remove or edit. 
- **How useful is it for your own digital twin? Will you use it in your final?**
I will not model a building in my final, because my twin uses existing NRW data. The QGIS part is useful, though: I will use the same tools to select the Innenstadt polygon from the district boundary, clip the stops to it, and save the results as GeoJSON and GeoPackage. I will not use the Blender steps for separating faces.

### Exercise A3: Creating a 3D building in Blender

**Result**

![Exercise A3 result]
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Basic%20cube.mtl
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Basic%20cube.obj
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Building%20output.PNG
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Cube%20output.PNG
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/building.fbx

**Reflection**

- **What did you do?**
In this exercise I learnt more on how to use tools to make 3d models in Blender. TI used these tools (such as subdivide, loop cuts and extrusion, uv mapping) on a cube and then later made a 3d building from the 2d shapefile created earlier . I also assigned material to the faces of the building with different colours and textures (such as shine). The exercise also focused on checking whether all your faces of the model were facing the outside or not. Without this check, some of your walls may disappear.

The 3d building I created had a outlet for the water to flow thorugh, windows, different floors and different textures for each material type (such as brown to showcase wooden frames).

- **What did you struggle with, and how did you solve it?**
 This was one of the easier exercises for me so the only thing which i struggled a little with was where to place my cursor when sub dividing or extruding to do it correctly. Sometimes the loop cuts made would be vertical instead of horizontal and so on. However, I dealt with them by simply practicing and having patience.

- **How useful is it for your own digital twin? Will you use it in your final?**
This exercise taught me how a 3D model is built from faces, materials and normals. I will not model a building in my final, because the mesh and the LoD2 data already exist. The only thing I may use is checking face directions, which helps me find out why a building looks broken or missing in the LoD2 layer. Otherwise I will not use it.

### Exercise A4: Creating a 3D road network from OSM data

**Result**

![Exercise A4 result]
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Blender%20output%20Ex%204.PNG
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/QGIS%20Output%20Ex%204.PNG
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/buffer%201.rar
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/buffer%202.rar
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/road%20network%20clipped%20rd%20new.rar
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/road%20network.fbx
https://github.com/diptansu-roy/3D_DT_Course/commit/e6c04c3261c881fdc47e69ae3047ccb9d3807f5e

**Reflection**

- **What did you do?**
 I created a 3d model of the road network of the University of Twente campus area with QGIS and Blender. Firstly, I filtered and extracted the road network using Quick OSM and vector geoprocessing tools. I removed several attribute columns from the road types and turned them into shapefiles. The shapefiles of roads and the buffer of these roads were then exported into Blender to be converted into 3d fbx files to be used in Twinmotion later on for visualisation.

- **What did you struggle with, and how did you solve it?**
I struggled quite a bit with converting the osm data files into shapefiles due to there being too many attributes (shapfiles can only accept about 250 attributes). I thought I had deleted the extra unimportant columns from my data but the changes had not saved, so I could not understand why it was not working. I tried to convert them with a third party tool but Blender could not verify the geometry from those files. I ended up going back to QGIS and inspect each layer again where I found many of the changes I had made hadn't saved. So, I did them again and this time it worked perfectly.


- **How useful is it for your own digital twin? Will you use it in your final?**
I will not model roads in my final, because the my study area mesh already shows the streets. Two parts are still useful. First, extracting and filtering OSM data in QGIS is the same kind of work as keeping only the Innenstadt district transport stops in my study. Second, the problem with too many attributes in shapefiles is why my plan stores the stops as GeoJSON and GeoPackage (apart from visualisation), which do not have this limit.

### Exercise A5: Using Twinmotion to Visualise Data

**Result**

![Exercise A5 result]
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-a/Exercise%205%20Output%20and%20Videos  
Exercise 5 visualisation on Twinmotion: https://youtu.be/h5OS1vrxou0  
Exercise 5 output video: https://youtu.be/WhGHslicR7I  

**Reflection**

- **What did you do?**
As a final culmination of all the other exercises, in this one I visualised 3d buildings, roads and the landscape using Twinmotion. The buildings, parking and roads of the University of Twente campus were loaded into Twinmotion as geometries along with my own building which I had previously modelled. All these elements were placed on top of the DSM I created in the very first exercise. Next, I tweaked the environment to add effects such as trees, grass, material on buildings, snow, rain, fog etc. I also added dynamic elements such as a cycling path and pedestrians. Finally, I exported a video showcasing my complete 3D model after troubleshooting and aligning everything.

- **What did you struggle with, and how did you solve it?**
The most trouble I faced was definitely aligning all the elements together as their pivots were not synced. Bringing them to 0,0,0 coordinates still put them afar as some had RD coordinates in them and other elements did not (like the DSM). I fixed it by centring the pivot.

Being a computationally demanding software, Twinmotion also crashed making me lose some progress. Therefore, I did some of the steps twice and tried to reduce my graphics setting so that the software doesn't crash again.

- **How useful is it for your own digital twin? Will you use it in your final?**
I will not use Twinmotion, because my twin is a web page built with CesiumJS. The lesson about alignment is still important: the mesh, the LoD2 buildings and the attraction labels must use the same coordinate system, or they will not line up. For my final video, I will record the web page instead of exporting from Twinmotion.

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/Ex8b.png
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/Ex8b_Notes.docx
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/Output%203d.png
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/area_manifest.json
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/columns_provenance.csv
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/figures_of_record.json
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/twin_twekkelerveld.gpkg

**Reflection**

- **What did you do?**
 I built a small digital twin of Twekkelerveld in Enschede that links energy, ecology and mobility using open data, Python scripts and QGIS. I took the boundary and CBS figures from PDOK, made a table of all buildings from BAG and joined the 3D BAG heights and roofs by building ID. For energy I multiplied the CBS average gas and electricity use per dwelling by the dwellings per building and estimated rooftop PV from roof areas and the PVGIS yield. For ecology I subtracted the AHN terrain model from the surface model to get tree canopy, and tested the height threshold (11.5% at 2 m, 8.5% at 3 m, 5.2% at 5 m), keeping 3 m. For mobility I measured straight-line distance to the nearest OSM bus stop and charger. In QGIS I styled the buildings by score, added labels and exported a print layout as a 300 dpi PNG.
- **What did you struggle with, and how did you solve it?**
 I struggled in several places as the exercise was quite large. Firstly, my code on ecology to extract canopies was not working. I fixed that with the help of an AI LLM agent and my own limited coding skills. Secondly, the QGIS hover to inspect label feature was not working. After several rounds of troubleshooting and restarting I finally got it to work. Very frequently I got lost as to where I am supposed to complete the TODOs and had to parse through the code many times.
- **How useful is it for your own digital twin? Will you use it in your final?**
This exercise is useful for the data preparation in my project, even if my twin has a different topic. I will use the same methods: Python scripts that filter data by a boundary, join tables by an ID (the stops and the timetable) and reduce a large file to the fields I need. I will also use QGIS to style and label features. I am not confident with coding, so I will keep the scripts short and test them early. Instead of energy, ecology and mobility analysis, my focus lies on weather and public transport data integration.

### Exercise B2: Sensor data integration

**Result**
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/enschede-sensor-twin.rar
https://github.com/diptansu-roy/3D_DT_Course/blob/main/midterm/figures/track-b/Output.PNG

**Reflection**

- **What did you do?**
I integrated temperature data of Enschede from a live sensor (RIVM Samen Meten box SMC_19460) into my digital twin using APIs and a virtual environment. The web page showcasing the temperature data was running on a server created using HTML, CSS and Javascript. The API automatically recovers the readings and displays it. HTML and CSS were used to create and design the page, Javascript to incorporate the live sensor readings being reflected from the API integration. The virtual environment was built to keep the project's Python packages (FastAPI, Uvicorn, HTTPX) separate from the rest of the computer. That way the versions don't clash with other projects, and the project can be reinstalled from requirements.txt on any machine.

- **What did you struggle with, and how did you solve it?**
I struggled with the initial environment setup as I had a different version of python installed. I changed the commands and it worked. Secondly, there was an indentation error in the css code which VSCode pointed out and I corrected in the 41st line. Also while creating the initial files inside the sensor folder, every file ended with .txt which I had to remove for them to work as the extensions I had assigned.

- **How useful is it for your own digital twin? Will you use it in your final?**
This is the most useful exercise for my final as my twin also needs live data in a local web page; i.e. weather and train departures from the InfraNode API instead of a sensor. JavaScript requests the data, reduces it to the fields needed, and shows it with its timestamp. The virtual environment and requirements.txt also help me make my Python script reproducible. I will use this in my final.

## AI Usage Declaration

Artificial Intelligence has been used to help in the development and correction of this exercises answer sheet as per the AI usage policy guidelines.
Tool Used: Anthropic Claude LLM Sonnet 5.5 Model
