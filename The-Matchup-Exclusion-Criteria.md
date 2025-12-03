The OBPG's make_matchup tool uses a strict methodology to reject satellite pixels that are likely contaminated or of low quality.

The criteria can be broken down into two main categories: Spatial/Temporal Constraints and Satellite Data Quality Flags.

### Spatial and Temporal Constraints
These are set to ensure the satellite observation is as close as possible to the field measurement in both space and time.

* Box Size: The script extracts a box of satellite pixels around the in-situ point, typically a 5×5 pixel box (the default), but it can be adjusted to an odd number between 3 and 11.

* Minimum Valid Pixels: A matchup is rejected if there are not enough valid satellite pixels within the box to compute a statistically robust mean. The default is usually 50% minimum valid satellite pixels required in the box.

* Maximum Time Difference: The satellite overpass time must be within a maximum time difference of the in-situ measurement. The typical default for find_matchup is ±3 hours, though studies often apply stricter criteria (e.g., ±30 minutes) to enhance quality.

* Maximum Satellite Zenith Angle (Viewing Angle): The angle at which the satellite views the pixel is restricted. An angle that is too large means the satellite is looking through a very long path of atmosphere, which increases errors in the atmospheric correction. A common default limit used in the tools is  $70^\circ$.
 

### Level-2 Data Quality Flags

The core of the exclusion process is the use of Level-2 (L2) Quality Flags . The satellite processing software sets a binary flag for each pixel to indicate potential issues. Pixels with any of the following critical flags set are typically excluded by the make_matchup script:

Flag Name | Short Description | Why it's Excluded
-- | -- | --
ATMFAIL | Atmospheric correction failure | Indicates the critical step of removing atmospheric noise failed, making the ocean signal invalid.
LAND | Pixel is over land | Measurements must be over water.
HIGLINT | Sunglint: reflectance exceeds threshold | Direct reflection of the sun off the water surface contaminates the signal.
HILT | Observed radiance very high or saturated | Indicates the sensor was overloaded, often by very bright clouds.
CLDICE | Probable cloud or ice contamination | Clouds or ice severely block or distort the ocean signal.
STRAYLIGHT | Probable stray light contamination | Light from outside the intended field of view (e.g., from adjacent bright clouds) contaminates the pixel.
HISOLZEN | Solar zenith exceeds threshold | The sun is too low in the sky, leading to large uncertainties in atmospheric correction.
NAVFAIL | Navigation failure | The geolocation of the pixel is suspect.
SEAICE | Probable sea ice contamination | Similar to clouds, ice invalidates the ocean color retrieval.

***






