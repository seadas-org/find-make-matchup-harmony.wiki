
Harmony is a modern system designed to prepare **analysis-ready data** in the cloud, which makes it highly complementary to the traditional matchup process.

### 1. What are NASA Harmony Services?

**Harmony** is NASA's Earthdata Cloud Services System, designed to provide access to services that can **transform data** from various Distributed Active Archive Centers (DAACs). Its primary goal is to increase the usability of NASA's large and growing Earth science datasets.

Its core capabilities include:

* **Subsetting:** Allows users to request only the data they want, filtered by a specific geographic region (bounding box), temporal range, or by variable.
* **Reprojection:** Converts data from its native coordinate reference system (CRS) to a CRS needed for analysis.
* **Reformatting:** Converts data from native formats (like NetCDF) into cloud-optimized formats (like Zarr or Cloud Optimized GeoTIFF).

### 2. How Harmony Relates to the Matchup Workflow

The **find and make matchup** process is all about isolating a single satellite data point (a small $5 \times 5$ pixel box) at a precise time and location to compare with a field measurement. Harmony's subsetting features directly enable this:

* **Streamlining the "Find" Step:** Instead of manually running `find_matchup` to get a list of large satellite granule files and then downloading them, you can use the Harmony API (often via the `harmony-py` Python library) to submit a request defined by the in-situ measurement's location (spatial subset) and time (temporal subset).
* **Creating Analysis-Ready Data:** Harmony returns the satellite data already **cropped** to the area of interest, significantly reducing the size of the data transferred and the processing time required on the user's side.
* **Facilitating the "Make" Step:** By pre-subsetting the satellite data to the required spatial and temporal constraints, Harmony handles the most intensive data reduction task. The user can then focus on running the final, computationally-light step of applying the specific exclusion criteria (like the flag masks for clouds, glint, etc.) and performing the final statistical averaging (median/mean) to complete the matchup.

In essence, Harmony helps move the heavy lifting of data preparation from the user's local machine into the **NASA Earthdata Cloud**, making the matchup workflow faster and more efficient.