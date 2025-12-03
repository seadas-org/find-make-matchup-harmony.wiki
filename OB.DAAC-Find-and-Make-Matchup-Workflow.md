The **find and make matchup workflow** is a process used by the NASA Ocean Biology Processing Group (OBPG) to validate satellite ocean color data by comparing it to in-situ (field) measurements. This workflow involves two main steps, often performed using Python scripts available in the **OCSSW software suite** (part of SeaDAS):

### 1. Find Matchup (using `find_matchup`)
This initial step is about identifying which satellite data files correspond to a specific set of field measurements in space and time.

* **Goal:** To locate and retrieve the names and download links for **Level-2 (L2) satellite granules** that are near the location and time of the in-situ measurements.
* **Input:** The script requires **time and point/region information**, usually from a validated **SeaBASS file** (SeaWiFS Bio-optical Archive and Storage System) which contains the in-situ latitude, longitude, and date-time data. You also specify the satellite/instrument (e.g., MODIS-Aqua, VIIRS).
* **Key Parameters:**
    * **In-situ location and time** (either directly or via a SeaBASS file).
    * **Maximum time difference** (e.g., $\pm 3$ hours) allowed between the satellite overpass and the field measurement time.
* **Output:** A list of relevant **L2 satellite file names** and their corresponding download links from the OB.DAAC.

---

### 2. Make Matchup (using `make_matchup`)
This step performs the actual extraction and collocation of the satellite and in-situ data.

* **Goal:** To extract, filter, and append the satellite data (from the L2 files found in step 1) to the in-situ data in the SeaBASS file, creating the final "matchup."
* **Input:** The **L2 satellite netCDF file(s)** and the original **SeaBASS file(s)**.
* **Key Parameters and Process:**
    * **Box Size:** Specifies the size of the satellite data area to be extracted around the in-situ point (e.g., a default **$5 \times 5$ pixel box**).
    * **Filtering:** The script applies match-up **exclusion criteria** (like maximum solar zenith angle or minimum valid satellite pixels) to ensure the data quality is acceptable for comparison.
    * **Extraction:** The satellite variables are extracted for the pixels meeting the criteria.
* **Output:** The original SeaBASS file is modified to include the **matched-up satellite variables** as additional fields/columns, along with relevant metadata, allowing for statistical analysis like **Bland-Altman or scatter plots** for validation.

These tools are crucial for validating the quality of the satellite-derived ocean color products by comparing them against reliable field measurements collected and stored in the **SeaBASS** repository.

Would you like to know more about the **SeaBASS file format** or the **match-up exclusion criteria**?