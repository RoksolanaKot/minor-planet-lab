# 🪐 Minor Planet Lab
### Asteroid Data & Discovery

**Minor Planet Lab (MPL)** is a web app (built with Streamlit) for analyzing minor planet discoveries, exploring their orbital and physical properties and visualizing their orbits.  It combines data from the Minor Planet Center (MPC) and NASA/JPL Small-Body Database (SBDB). The application provides tools to explore minor planet populations in monthly intervals, generate discovery statistics, identify objects with extreme parameter values and examine statistical distributions across orbital classes. MPL includes an interactive **Orbit Viewer**, allowing you to explore the orbits of individual asteroids, selected orbit types or all objects discovered in the interval.  
  

<img width="1649" height="852" alt="MPL-orbit-viewer" src="https://github.com/user-attachments/assets/db1c3edb-3961-487f-9f3b-a0cb5bf1c1c6" />

  
Link to the application: https://minorplanetlab.streamlit.app/

## Features
- **Monthly Discovery Analysis** - Explore minor planet discoveries by month and year, using the full catalog of objects discovered in the interval or filtering by selected object classes and orbital groups.
- **Population Overview & Statistics** - View catalog summaries, data availability, and statistical information for the selected population.
- **Discovery Rankings** - Create separate rankings for provisional discoveries by observatory (using initial observation) and numbered minor planets by credited discoverer (including WGSBN corrigenda).
- **Orbital & Physical Parameter Analysis** - Explore the distributions of minor planets and identify objects with extreme parameter values - perihelion distance (q), aphelion distance (Q), absolute magnitude (H), semi-major axis (a), eccentricity (e) and inclination (i).
- **Asteroid Profiles** - Look up objects in the monthly catalog and analyze their available parameters (including an individual 3D orbit viewer).
- **Interactive Orbit Viewer** - View all objects discovered in the monthly interval or selected populations - Solar System "reference" frame, orbital class filters.
- **CSV Data Export** - Download the filtered dataset or the full monthly catalog.

All plots can be zoomed in (via scroll) and downloaded as PNG files.


## Getting Started
The easiest way to use Minor Planet Lab is through the live web app (deployed on Streamlit Community Cloud) [here](https://minorplanetlab.streamlit.app/). No local installation is required. To start:  
<br>
**1. Select a time period** - choose a specific month and year (from 1800 to the current year).   
<br>
**2. Filter populations and orbital classes (optional)** - choose whether to analyze the full monthly catalog, or selected groups.  
<br>
**3. Explore the available tools** - described in the [Features](https://github.com/RoksolanaKot/minor-planet-lab/blob/main/README.md#features) section.  
<br>

<img width="1820" height="626" alt="dashboard" src="https://github.com/user-attachments/assets/5e03bd47-7037-4093-b0a3-780547048d80" />


## Data Sources & Methodology

As mentioned, Minor Planet Lab combines and processes data from the Minor Planet Center (MPC) and JPL Small Body Database (JPL) - both sources provide complementary information used in the app.
### Data sources
- **Minor Planet Center** - provides minor planet catalog data (with provisional and permanent designations of all objects), discovery records, observations and orbital classifications.
- **JPL Small-Body Database (SBDB)**  - supplies single-epoch orbital elements, absolute magnitudes and additional object characteristics.

### Monthly catalogs & data processing
Monthly catalogs are created using the MPC List API. Objects are assigned to a given month based on the half-month code (in the primary provisional designation). JPL SBDB records are retrieved through the SBDB Query API and matched to objects listed by MPC, using their provisional or numbered designations. MPC orbital parameters take precedence over JPL values (where available), JPL data is primarily used to supplement missing parameter values. The application preserves the distinction between MPC catalog values and the separate JPL orbital solutions used for visualization (Ω, ω and epoch).

### Orbital classes & population filters
Standard orbital classes are retrieved from the official MPC List API. Additional populations are identified using JPL SBDB data or approximate orbital-element ranges.
- **Centaurs** are identified using the JPL orbit class `CEN`.
- **Hildas**, **Hungarias** and **Phocaeas** are filtered using approximate ranges of semi-major axis (a), eccentricity (e) and inclination (i).

The Hilda filter identifies candidates in the 3:2 orbital resonance region with Jupiter (note that confirmation requires dynamical analysis). These additional orbital-group filters are still in beta (and may not be fully accurate).

### Discovery statistics and rankings
Discovery rankings are calculated separately for provisionally designated and numbered minor planets. 

- **Provisional designations** - MPC observational records are checked for the ADES discovery flag ( `disc` ), with the OBS80 discovery asterisk ( `*` ) used as a fallback. Observatory codes (`stn`) are matched to observatories through the MPC Observatory Codes API. Rankings are based on the observatory linked to the initial observation. 
 
- **Permanent designations** - discovery information is retrieved from the MPC `numberedmps.json.gz` file. Discoverer and site credits are obtained from dedicated fields (and supplemented by WGSBN corrigenda). Rankings are grouped by credited discoverer.

### Orbit Viewer
The Orbit Viewer uses orbital elements retrieved from JPL SBDB - semi-major axis ( `a` ), eccentricity ( `e` ), inclination ( `i` ), longitude of the ascending node ( `Ω` ) and argument of perihelion ( `ω` ).
Each asteroid orbit is plotted using its object-specific JPL epoch (Julian Date, TDB) - ensuring a consistent set of elements for reconstructing individual orbits and selected populations.  

The visualization has several limitations:  

- It displays orbital shapes, not the current positions of asteroids along their orbits.

- It does not simulate gravitational interactions or propagate orbits over time.

- Planetary orbits serve as an illustrative reference frame (rather than precise ephemerides).

- Only closed elliptical orbits ( `a > 0`, `0 ≤ e < 1` ) with complete orbital elements are displayed. Objects with incomplete data or parabolic and hyperbolic trajectories are excluded. 
### Data retrieval & caching
Data is fetched directly from the MPC and JPL SBDB APIs. To reduce unnecessary requests and improve performance, results are cached for 24 hours. MPC requests are rate-limited to stay within API limits (up to 4 req/s - below the 5 req/s limit). Catalog data is fetched in paginated batches (up to 50,000 records) to handle large monthly populations.

### Limitations
- Minor Planet Lab has not yet been fully optimized for mobile devices. Some interface elements, plots or other content may appear misaligned on smaller screens (or not display correctly). 
- Analysis of a large number of objects simultaneously (particularly in the Orbit Viewer) may exceed the app's RAM limit on Streamlit Community Cloud. This may cause lag and prevent data from rendering - reducing the number of displayed objects helps avoid these issues.
- Newly numbered objects from recent Discovery Circumstances are indexed in the discovery ranking without discoverer or discovery site - the JSON file ( `numberedmps.json.gz` ) updates after the next Minor Planet Circular. 

## Running Locally
The application currently runs in Python 3.14.11.  
<br>
To run Minor Planet Lab locally, follow these steps:  
<br>
**1. Clone the repository**
```bash
git clone https://github.com/RoksolanaKot/minor-planet-lab.git
cd minor-planet-lab
```
**2. Install requirements.txt with dependencies** 
```bash
pip install -r requirements.txt
```
**3. Run the application**
```bash
streamlit run app.py
```

The app should open in your default web browser - if not, copy and paste the local link from your terminal. Note that an internet connection is required to retrieve data from the MPC and JPL SBDB. 


## Citing MPL
If you find Minor Planet Lab useful in your research, outreach or education, please cite it as described in the [CITATION.cff](https://github.com/RoksolanaKot/minor-planet-lab/blob/main/CITATION.cff).

## Contact
Minor Planet Lab is an independent project created by Maria Wicher, an amateur astronomer, citizen scientist and science communicator based in Poland. If you notice any possible bugs, inaccuracies or have ideas for further improvement, feel free to open an issue on GitHub (see [CONTRIBUTING.md](https://github.com/RoksolanaKot/minor-planet-lab/blob/main/CONTRIBUTING.md)) or contact me directly via email (mariajozefinawicher@gmail.com) or on my social media profiles (X, Bluesky or Facebook).


<a href="mailto:mariajozefinawicher@gmail.com">
  <img width="32" height="32" alt="mail" src="https://github.com/user-attachments/assets/88a4a223-ff85-468b-aa0b-522e36d8de6d" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://x.com/RoksolanaKot">
  <img width="32" height="32" alt="X" src="https://github.com/user-attachments/assets/b0ef9bc2-e279-4bb3-a049-8637031ff5e6" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://bsky.app/profile/mariawicher.bsky.social">
  <img width="32" height="32" alt="Bluesky" src="https://github.com/user-attachments/assets/d53facd1-c74c-4f46-b8fb-4356315ed488" />
</a>
&nbsp;&nbsp;&nbsp;
<a href="https://www.facebook.com/profile.php?id=100011454534281">
  <img width="32" height="32" alt="Facebook" src="https://github.com/user-attachments/assets/5e071d3d-5a2d-499e-83a3-50cebfe88371" />
</a>

## License
Minor Planet Lab is open source and licensed under the MIT License (see the [LICENSE](https://github.com/RoksolanaKot/minor-planet-lab/blob/main/LICENSE) file for details). 


