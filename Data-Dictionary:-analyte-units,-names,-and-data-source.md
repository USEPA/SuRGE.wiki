We need to adopt analyte names and reporting units that are consistent between the three analytical laboratories (MASI, ADA, AWBERC, daniels).  I suggest that we adopt the analyte names and units shown in the table below.  For example, the data frame would have a `nh4` column and a `nh4_units` column.  The value in `nh4_units` would be "ug_n_l".

Several inorganic nutrient analytes (no2, no2_3, oP) are quantified via ion chromatography and colorometric methods.  The ion chromatography results are reported in the anion files and the colorometric results are reported in the nutrient files.  We will always give preference to the colorometric results.


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/JBEAULIE/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/JBEAULIE/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



analyte | units | data source
-- | -- | --
site_depth | m | field measurement
ch4_diffusion_best | mg ch4 m-2 h-1 | Floating chamber, best fitting model
ch4_ebullition | mg ch4 m-2 h-1 | inverted funnel
ch4_total | mg ch4 m-2 h-1 | diffusion + ebullition
co2_diffusion_best | mg co2 m-2 h-1 | Floating chamber, best fitting model
co2_ebullition | mg co2 m-2 h-1 | inverted funnel
co2_total | mg co2 m-2 h-1 | diffusion + ebullition
n2o_ebullition |mg n2o m-2 h-1 | inverted funnel
nh4 | ug_n_l | colorometric
no2_3 | ug_n_l | colorometric
no3 | ug_n_l | colorometric
no2 | ug_n_l | colorometric
tn | ug_n_l | colorometric
tp | ug_p_l | colorometric
op | ug_p_l | colorometric
doc | mg_c_l | combustion, IR detection
toc | mg_c_l | combustion, IR detection
f | mg_l | ion chromotography
cl | mg_l | ion chromotography
br | mg_l | ion chromotography
so4 | mg_l | ion chromotography
al | mg_l | Inductively Coupled Plasma-Mass Spectrometry
as | mg_l | Inductively Coupled Plasma-Mass Spectrometry
ba | mg_l | Inductively Coupled Plasma-Mass Spectrometry
be | mg_l | Inductively Coupled Plasma-Mass Spectrometry
ca | mg_l | Inductively Coupled Plasma-Mass Spectrometry
cd | mg_l | Inductively Coupled Plasma-Mass Spectrometry
cr | mg_l | Inductively Coupled Plasma-Mass Spectrometry
cu | mg_l | Inductively Coupled Plasma-Mass Spectrometry
fe | mg_l | Inductively Coupled Plasma-Mass Spectrometry
k | mg_l | Inductively Coupled Plasma-Mass Spectrometry
li | mg_l | Inductively Coupled Plasma-Mass Spectrometry
mg | mg_l | Inductively Coupled Plasma-Mass Spectrometry
mn | mg_l | Inductively Coupled Plasma-Mass Spectrometry
na | mg_l | Inductively Coupled Plasma-Mass Spectrometry
ni | mg_l | Inductively Coupled Plasma-Mass Spectrometry
pb | mg_l | Inductively Coupled Plasma-Mass Spectrometry
p | mg_l | Inductively Coupled Plasma-Mass Spectrometry
sb | mg_l | Inductively Coupled Plasma-Mass Spectrometry
si | mg_l | Inductively Coupled Plasma-Mass Spectrometry
sn | mg_l | Inductively Coupled Plasma-Mass Spectrometry
sr | mg_l | Inductively Coupled Plasma-Mass Spectrometry
s | mg_l | Inductively Coupled Plasma-Mass Spectrometry
v | mg_l | Inductively Coupled Plasma-Mass Spectrometry
zn | mg_l | Inductively Coupled Plasma-Mass Spectrometry
microcystin | ? | ELISA
phycocyanin_lab | ug_l | fluorescence of phosphate buffer extraction
chla_lab | ug_l | fluorescence of acetone extraction
phycocyanin_sonde | ug_l | in situ fluorescence
chla_sonde | ug_l | in situ fluorescence

</body>

</html>
