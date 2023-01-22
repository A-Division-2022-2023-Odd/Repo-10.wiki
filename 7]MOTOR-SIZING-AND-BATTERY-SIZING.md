### MOTOR SIZING 
Mass=density*volume 


mass= 155*(0.06 * 0.06 * 0.05)
   

 =0.0279 kg


HORIZONTAL FORCE= co.eff of friction * mass* gravity


F= 0.5 * 0.0279 * 9.81


F=0.136N


TORQUE= radius*force 


T=7*0.136

T=0.952
T*Factor of safety 

T*1.5=1.42~1.5

DC MOTOR = 200rpm

### BATTERY SIZING 
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/manga/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/manga/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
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
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



COMPONENT | VOLTAGE | CURRENT | CURRENT*FACTOR OF SAFETY(1.2)
-- | -- | -- | --
Arduino mega | 12v | 100mA | 120mA
Dc motor (200 rpm) | 12v | 300mA | 360mA



</body>

</html>



