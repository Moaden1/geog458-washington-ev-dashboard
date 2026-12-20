# Washington Electric Vehicle (EV) Charging Infrastructure Dashboard

**By:** Mohamed Aden  
**For:** GEOG 458 — Advanced Digital Geographies (Autumn 2026)  
**Live Dashboard:** https://moaden1.github.io/geog458-washington-ev-dashboard/  
**GitHub Repository:** https://github.com/Moaden1/geog458-washington-ev-dashboard  

---

## Main Intention

Washington is one of the leading states for electric vehicle (EV) adoption in the United States, reaching 287,391 registered passenger EVs (6.01% of all registered passenger vehicles in WA) as of October 31, 2026. Statewide totals hide a sharp geographic divide on the other hand. Adoption and public charging infrastructure are heavily concentrated along the I-5 Puget Sound corridor, while rural counties in eastern Washington and along the Olympic Peninsula face far lower adoption rates and wide gaps between fast-charging stations.

The main intention of this dashboard is to bring passenger EV adoption, 10-year county-level growth trends (2017–2026), highway corridors, and public charging infrastructure into one coordinated interactive page. As opposed to forcing viewers and users to read adoption tables and charging maps separately, the dashboard lets users compare where EVs are growing fastest against where Level 1, Level 2, and DC Fast (Level 3) chargers actually exist—and test real-world charging coverage anywhere in the state using interactive geodesic radius queries.

---

## Target Audience

This dashboard is designed for two primary groups and can be clearly utilized by:

* **Regional planners, utility providers, and policymakers (such as WSDOT and other transit-related agencies):** Stakeholders evaluating EV infrastructure equity who need to identify rural counties and cross-state highway stretches where EV growth or travel corridors outpace public DC fast-charging access as the need for charging infrastructure grows over time. 
* **Current and prospective EV drivers:** Washington residents planning regional road trips or weighing EV ownership who want a quick way to inspect Tesla and non-Tesla fast-charging coverage along major corridors like I-5, I-90, and US-101.

---

## Initial Design Sketch and Visual Encoding

![Design Sketch](./sketch.jpeg)

From the initial sketch, I designed around a split-screen layout with a coordinated dynamic (depending on what the user does/selects on the map) sidebar on the left paired with a full-height interactive Mapbox GL JS canvas on the right, taking inspiration from and extending (GEOG458'S) lab six's page layout. I chose Mapbox's dark-v1 basemap intentionally so the county choropleth, highway lines, and bright point markers have a clear visual hierarchy without competing with bright daytime road labels or terrain shading, regardless of the mouse's position on the screen. Additionally, choosing a darker basemap was also a personal preference to be easier on my eyes, as I typically use dark mode on nearly everything I use on my personal computer. In the future, I feel it could serve well to allow the user the ability to choose a light or dark basemap with a toggle of some kind.

Each geometry type uses distinct visual variables to avoid clutter:

* **County Polygons (Ratio):** A five-class sequential dark-to-light (darker indicates lower adoption rate) choropleth encoding normalized passenger EV share (with breaks `<1.0%`, `1.0%–1.9%`, `2.0%–3.4%`, `3.5%–4.9%`, and `>5.0%`). Using adoption percentage rather than raw EV counts allows the registration counts to become immediately digestible for viewers/users in the map.
* **Charging Stations (Ordinal Points):** Distinct hues paired with zoom-interpolated circle radii so **DC Fast (Level 3) and Tesla** stations immediately stand out above **Level 2** and **Level 1** stations.
* **Highway Corridors (Nominal/Ordinal Lines):** Interstates (`IS`) render brighter and thicker (`#e2e8f0`, 2 px) than U.S. Routes (`US`, `#94a3b8`, 1.1 px) to frame long-distance travel patterns without (visually) overpowering or obscuring the charger points.
* **Linked Sidebar and Chart:** Using a yellow text color to draw users' attention to important/useful dashboard features, county focus outlines, headline KPIs, the Turf.js coverage ring, and the linked D3.js growth line so users can visually track whatever area they are inspecting on the map. Using this space also allowed me to make the Mapbox canvas much less cluttered than if popups were enabled to stay given what users can do as of current while also offering users some information that will instead be pinned to the sidebar without obstructing the map.

---

## Data Sources

My dashboard combines four public datasets spanning all three vector geometry types plus tabular time-series data:

1. **Washington County Boundaries (`WAcounties.geojson`, Polygons):** 39 Washington county geometries used from our Lab 6 base layer, serving as the spatial target for the county-level EV (registrations) join in creating the EV adoption rate choropleth map.
2. **WA DOL EV Population Size History (`Electric_Vehicle_Pop....csv`, Tabular):** Monthly county vehicle registration records from the Washington State Department of Licensing spanning January 2017 through October 31, 2026 (including total EVs, BEVs, PHEVs, total vehicles, and percent EV).
3. **Public EV Charging Stations (`wapublicchargestations.geojson`, Points):** Downloaded from WSDOT's EV-MAP portal and filtered in-portal to `State = WA` and `Access = Public`, yielding over **3,300 public charging stations** (just in WA) with port counts by charging level and network name.
4. **WSDOT State Routes 1:500K (`WSDOTHistoricStateRouteData500K_2025....geojson`, Lines):** Official 2025 Washington state highway linework, filtered (dynamically) in Mapbox to Interstates (`IS`) and U.S. Routes (`US`).

---

## Workflow

I built the dashboard as a single-page web application using **Mapbox GL JS v3.7.0**, **D3.js v7**, and **Turf.js v6**, extending the coordinated sidebar and chart architecture introduced in Lab 6 across four public Washington datasets:

1. **Dataset Collection & Pre-Export Filtering:** Collected four public Washington datasets—reusing the 39-county GeoJSON from Lab 6 alongside WA DOL EV registration history, WSDOT state highways, and NREL public charging stations—and used the WSDOT EV-MAP portal's in-browser **Set Filter** tool before exporting to restrict the charging station GeoJSON strictly to Washington (`WA`) and public-access stations.
2. **Parallel Loading, Cleaning & Attribute Join:** Loaded all four datasets concurrently via `Promise.all()` (`d3.json()` and `d3.csv()`), cleaned the WA DOL CSV, and finally performed a client-side attribute join in JavaScript—matching `County` to `NAME10` to attach 2017–2026 passenger EV totals and adoption shares directly onto each county polygon, ultimately creating the choropleth shown.
3. **Core Dashboard & Visual Architecture:** Extended the Lab 6 layout onto a `dark-v11` Mapbox basemap with three coordinated geometry layers (county choropleth polygons, highway corridor lines, and charging station points) tied directly to the sidebar information (KPIs) and linked D3.js EV growth trend chart.
4. **Spatial Analysis & Navigation Tools:** Added a Turf.js geodesic radius tool (`turf.circle()` and `turf.distance()`) to evaluate station counts and nearest DC Fast distance within selectable radius bounds, `map.flyTo()` corridor buttons (I-5 Puget Sound, I-90 East–West, US-101 Olympic, and Statewide), and a synced Puget Sound inset map to keep dense metro clusters readable alongside the statewide view.
5. **Deployment:** Version-controlled the application and supporting datasets in Git and published the live dashboard through GitHub Pages.

---

## Hardships, Troubleshooting, and Unresolved Trade-offs

Working directly with live public geospatial exports surfaced several data and UI engineering issues that required iterative debugging:

* **Web Mercator (`EPSG:3857`) CRS Mismatch:** The WSDOT EV-MAP portal exported charging station point geometries in projected Web Mercator (`EPSG:3857`) coordinates (for example, `-13613953, 6014747`) instead of WGS84 `[longitude, latitude]`, causing Mapbox GL JS to fail to plot any stations when initially attempting to load the live server. After inspecting the raw GeoJSON properties in Python, I discovered clean `Longitude` and `Latitude` fields stored inside each feature's attributes, utilizing them to rebuild valid WGS84 point geometries dynamically in JavaScript on load to amend the mismatch.
* **Out-of-State & Non-Passenger Noise in Source Data:** The raw WA DOL CSV contained out-of-state owner addresses (such as NJ and FL), non-passenger commercial and truck records, and multiple monthly rows per year, while the charging station dataset initially included private and out-of-state stations. I resolved the CSV in JavaScript by filtering strictly to `State === 'WA'` and `Vehicle Primary Use === 'Passenger'` alongside removing duplicate entries. For the charging stations, I applied the portal's **Set Filter** option in the browser prior to exporting GeoJSON to remove private and non-Washington locations cleanly at the source.
* **Overlapping Popups & Pinning State Conflicts:** Layering interactive chargers over interactive counties caused county hover popups to overwrite charger tooltips; clicking sidebar filters accidentally cleared pinned counties; and clicking a charger locked Turf.js radius mode without an unpin path. To fix this, I added `queryRenderedFeatures` hover guards, sidebar outside-click guards, and a `selectedCharger` toggle (modeled and inspired by Lab 6's `selectedCounty` variable and its use) paired with a centralized `clearRadius()` reset. I also chose to display selected charger metadata inside the sidebar rather than leaving a persistent popup on the map (keeping popups strictly for hover) to reduce visual clutter.
* **GitHub Push Protection False Positive:** When pushing to GitHub Pages, GitHub's secret scanner flagged the public Mapbox `pk.` token in `index.html` as a secret key. After checking the indicated line with an error and confirming it was a public client-side token rather than a secret `sk.` key, I cleared the false positive so deployment could complete and the code could be successfully pushed.
* **Unresolved Improvements & Limitations:** Two UX goals remained unfinished before submission:
  1. *Independent county and out-of-county charger pinning:* I wanted to give users the ability to pin both a county and a separate charging station located *outside* that county at the same time without the radius coverage tool automatically applying, which on first thought is not too bad, but it will unpin the charger from the sidebar if you select off the remove the radius tool.
  2. *Sidebar density and vertical scrolling:* Even after tightening spacing and routing selected charger details into the sidebar, fitting search, filters, corridor jumps, Turf.js controls, KPIs, and the D3 trend chart still requires vertical scrolling on standard laptop screens.

---

## Final Product and Reflection

The completed dashboard now maps **287,391 passenger EVs** (**229,557 BEVs** and **57,834 PHEVs**, or **6.01%** statewide share/adoption rate) alongside **3,331 public charging stations**, clearly illustrating both Washington's rapid post-2021 adoption surge and the stark contrast between Puget Sound's dense fast-charging network and rural eastern/coastal gaps. Regardless of whether someone is already driving an EV or just thinking about making the switch, this dashboard can give a clear picture of what their ownership may look like across Washington. Beyond individual trip or purchase planning, it also serves as a baseline snapshot of where Washington's charging infrastructure stands right now, making it useful for planning across policy, utility, and regional infrastructure contexts. If I extend this project further, my top priorities for a second iteration would be to condense the sidebar into collapsible or more compact sections so the entire interface fits cleanly without vertical scrolling, as both the sidebar and canvas were both packed with information, risking overwhelming users.
