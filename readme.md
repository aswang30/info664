<h1>Visualizing ICE Detention Facilities in Each Congressional District Across the United States</h1>
<h2>Project Description</h2>
<body>This project maps the best-known locations of U.S. Immigration and Customs Enforcement (ICE) detention facilities in each U.S congressional district, using the ICE Detention Trends Dataset by the Vera Institute of Justice and overlays the data about ICE detention facilities with the 119th Congressional Districts dataset by the U.S. Department of Transportation (USDOT)/Bureau of Transportation Statistics (BTS) National Transportation Atlas Database (NTAD) that provides the boundaries of every congressional district in the United States. By analyzing this data, the aim is to garner more public oversight and accountability for where these detention centers are being built and operated. </body>
<h2>Rationale Statement</h2>
<body>By analyzing data on the locations of ICE detention centers overlaid with data from the 119th Congressional Districts dataset, the aim is to garner more public oversight and accountability for where these detention centers are being built and operated and giving the public more autonomy in accessing and viewing this information. Currently, much of ICE activity, specifically within their detention centers, goes unreported. Having these records be easily accessible allows for the public to be more cognizant of any mistreatment taking place within ICE facilities, specifically if it is happening within the congressional district they live in. </body>
<h2>Workflow</h2>
<h3>Overview</h3>
<body>This project required collecting and analyzing ICE facilities data and Census data on the boundaries of every congressional district in effect from January 2025-2027 in the United States, which included utilizing Python libraries. These libraries include geopandas, requests, pandas, and Plotly.</body>

<h3>Imports</h3>
<ul><li>‘plotly.express’ as px</li>
<li>‘geopandas' as gpd</li>
<li>‘plotly.graph_objects’ as go</li>
<li>‘pandas’ as pd</li>
<li>‘json’</li>
</ul>

<h2>Further Uses</h2>
<body>There is opportunity to build upon this work by including more temporal storytelling, using datasets from the various years and creating more interactive components, including hyperlinking to the representative’s contact form URL.</body>
<h2>Files List</h2>
<ul><li>Used the 119th Congressional Districts dataset by the U.S. Department of Transportation (USDOT)/Bureau of Transportation Statistics (BTS) National Transportation Atlas Database (NTAD) that provides the boundaries of every congressional district in effect from January 2025-2027 in the United States (https://data-usdot.opendata.arcgis.com/datasets/usdot::congressional-districts/about)</li> 

<li>Used facilities.csv from the ICE Detention Trends Dataset by the Vera Institute of Justice (https://github.com/vera-institute/ice-detention-trends#facilitiescsv) </li>
</ul>
