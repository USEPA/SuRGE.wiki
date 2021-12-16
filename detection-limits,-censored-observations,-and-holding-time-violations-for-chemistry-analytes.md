**detection limits**

Measured concentrations that exceed the method detection limit (MDL) will not be flagged (see xx_flag below).  This includes values that are above the MDL, but below the quantitation limit (QL).

**xx_flag**

Each chemistry analyte will have a xx_flag field (i.e., no2_qual) with a value of "" or "<".  A value of "<" indicates the measurement was below the method detection limit.  In cases where one duplicate was below the detection limit, but the other was above, the aggregated value will have a xx_flag value of "" (see issue #12).

**xx_qual**

The xx_qual field is used to indicate when sample holding times have been violated (see holding times below).  This field is class "logical" with values of "TRUE" or "FALSE" indicating that holding times were or were not violated, respectively.  Groups of analytes that are analyzed simultaneously may have a single xx_qual field, rather than separate fields for each analyte.  For example, 21 metal analytes are measured simultaneously via ICP.  We can use a single `metals_qual` field for all metal analytes.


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



analyte | holding time (days)
-- | --
nh4 | 28
no2_3 | 28
no3 | 28
no2 | 28
tn | 28
tp | 28
op | 28
doc | 28
toc | 28
fluoride | 28
cl | 28
br | 28
so4 | 28
al | 60
as | 60
ba | 60
be | 60
ca | 60
cd | 60
cr | 60
cu | 60
fe | 60
k | 60
li | 60
mg | 60
mn | 60
ni | 60
pb | 60
p | 60
sb | 60
sn | 60
sr | 60
s | 60
v | 60
microcystin | 360
phycocyanin | 60
chla | 60



</body>

</html>
