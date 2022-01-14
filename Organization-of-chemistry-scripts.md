We have chemistry data from several different labs and years. We need to develop separate scripts to read in chunks of data that are formatted similarly. See link below for a list of all scripts needed to read in chemistry.

| Lab | Sample_year | Script                    |  Analytes   | Data file pattern | Notes | Status |
| --- |	----------- | ------------------------- |  --------   | ----------------- | ----- | ------ |
|R10  | 2018        | readChlorophyllR10_2018.R	|  chlorophyll | | Samples collect by Region 10 in 2018.| Script file exists, but no code written.|
|R10   |	2018	    |readNutrientsR10_2018.R	|  Orthophosphate (op) <br />Nitrite (no2)<br />Nitrite+nitrate (no2_3)<br />Ammonium (nh4)<br />Total organic carbon (toc)<br />Total nitrogen (tn)<br />Total phosphorus (tp)<br />| | Samples collect by Region 10 in 2018.|	In progress|
| CIN<br />RTP<br />NAR<br />USGS<br /> | 2021<br />2022<br />2023<br />| readNutrientsAwberc.R|oP<br />no2<br />no2.3<br />tp<br />tn<br /> | | Not all years for all labs<br /> (e.g., USGS only in 2021) | complete|
|R10<br />CIN<br />RTP | 2020 |	readNutrientsAda.R | Orthophosphate (op)<br />Total nitrogen (tn)<br />total phosphorus (tp)<br />Nitrate + nitrite (no2.3)<br />ammonium (nh4) | |TN and TP are unfiltered<br />All others filtered (DN) | complete|
| ADA |	2021<br />2022<br />2023 | readNutrientsAda.R | Orthophosphate (op) | oP<br />TN<br />TP<br />NO3+NO2NH4 |All filtered (DN) | complete|



