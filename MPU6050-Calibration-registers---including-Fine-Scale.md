# MPU6050 Calibration registers - including Fine Scale

## Using the below information, it is possible to get excellent results from the MPU6050

## Hardware offsets

The MPU6050 resets to a state where it has factory default hardware offsets for acceleration.

The Gyro offsets reset to zero at reset or power on.

<details>
  <summary>Calibration Registers</summary>

```
    // no idea what these are.... (temperature adjust??)
    MPU6050Inst.REG_XGOFFS_TC           = 0x00;  // Bit 7 PWR_MODE, bits 6:1 XG_OFFS_TC, bit 0 OTP_BNK_VLD
    MPU6050Inst.REG_YGOFFS_TC           = 0x01; 
    MPU6050Inst.REG_ZGOFFS_TC           = 0x02; 

    // there is no documentation of these
    MPU6050Inst.REG_X_FINE_GAIN         = 0x03;   // [7:0] fine gain
    MPU6050Inst.REG_Y_FINE_GAIN         = 0x04; 
    MPU6050Inst.REG_Z_FINE_GAIN         = 0x05; 

    // these are hardware offsets applied before hardware scale
    // so to set them, you must first calculate the X/Y/Z scale....
    // 16 bit BE. note retain bit zero - it has something to do with temperature adjustment.
    MPU6050Inst.REG_XA_OFFSET_H         = 0x06; 
    MPU6050Inst.REG_XA_OFFSET_L_TC      = 0x07; 
    MPU6050Inst.REG_YA_OFFSET_H         = 0x08; 
    MPU6050Inst.REG_YA_OFFSET_L_TC      = 0x09; 
    MPU6050Inst.REG_ZA_OFFSET_H         = 0x0A; 
    MPU6050Inst.REG_ZA_OFFSET_L_TC      = 0x0B; 

    MPU6050Inst.REG_XG_OFFS_USRH        = 0x13;  // User-defined trim values for gyroscope; supported in MPU-6050?
    MPU6050Inst.REG_XG_OFFS_USRL        = 0x14;  // initial values zero.  Not so important if using DMP as it auto-calibrates gyro.
    MPU6050Inst.REG_YG_OFFS_USRH        = 0x15;
    MPU6050Inst.REG_YG_OFFS_USRL        = 0x16;
    MPU6050Inst.REG_ZG_OFFS_USRH        = 0x17;
    MPU6050Inst.REG_ZG_OFFS_USRL        = 0x18;

```
</details>

### Acceleration hardware offsets and scale

`HW_OFFSET_ACC_MULTIPLE = 2048`

Each signed 16 bit value is at a nominal 1g = 2048 scale.  But this is a nominal scale, as the offset is applied BEFORE the hardware fine tune parameters.

To set the offsets, we need to do the following:

* Read the factory hardware scale factor.
* Measure the current output, averaging to remove noise.
* Scale the measured offsets by the hardware scale factor.
* Adjust the hardware offsets by the scaled measured offsets - retaining bit zero of the factory offset (temperature adjust?)

Up to this point, the hardware scale factors where unknown.

However, by reading/writing the registers `REG_X_FINE_GAIN`,`REG_Y_FINE_GAIN`,`REG_Z_FINE_GAIN`, and by experimentation, we find that:

`GAIN_n = 1 +  ((REG_n_FINE_GAIN >> 4)^8) * FINE_LSB`

where `FINELSB = 0.01563`

Hence the hardware scale is approximately 1 to 1.25 (note always > 1)

(Note - this is my empirical value found using .testScale() in MPU6050-calibrate.js - if anyone has a more rigourous approach to estimating this, please comment).

<details>
  <summary>How may this be implemented in the hardware?</summary>

We can imaging that the hardware offset registers generate a reference voltage.

The MEMS output creates a measurement voltage.

The difference is amplified through a differential amplifier who's gain is adjustable by fine gain, between 1 and 1.25.

The amplifier output is fed to the ADC, which results in the measurements we see.

</details>

### Gyro hardware offsets 

`HW_OFFSET_GYRO_DPS_MULTIPLE = 32.8`

Each signed 16 bit value is at a nominal 1dps = 32.8 scale.  
But this is a nominal scale, as the offset may be applied BEFORE the hardware fine tune parameters, if they exist.

Changing values in `(REG_n_FINE_GAIN & 0xf)` had no affect on acceleration - maybe these are the gyro fine gain bits?

Answers please on a postcard if you have the equipment/time to spin your MPU6050 at know rates, and establish any truth here....

Note that measured Gyro offsets in different orientations are different (see the table in the expanding section below).

If your MUP6050 use is on a platform where you are mainly at one orientation, I would recommend using the Gyro cal values and dmp.  With these, you will immediately get roll, pitch, yaw of stable zeros from the initial position.

For a fully comprehensive calibration and operation at the highest accuracy, you may be able to calibrate the gyro at MANY orientations, and store a Gyro offset matrix of some sort, and extrapolate between them, then by observing the acceleration direction, adjust the gyro offsets dynamically to account for the current orientation.  How this would interact with the dmp auto-calibration is an open question - we simply don't know if the dmp auto calabrate of gyro is continuous or happens once after 8-10 seconds (observing the dmp memory may reveal this?).

<details>
  <summary>Example offsets from one device</summary>

All values in g or dps (degrees per second).

factory hardware offsets: `{ acc: [ -1.208984375, 1.068359375, 0.53125 ], gyro: [ 0, 0, 0 ] }` (unscaled g)

factory hardware scaling: `{ acc: [ 1.07815, 1.10941, 1.17193 ] }` (ratios, read scale factors)

uncorrected bias (true scaled g, includes gravity on z): `"acc": [-0.0156, 0.0127, 1.3109], "gyro": [ -5.041, 0.876, -2.583 ]`

Calibration values required (unscaled g): `"acc": [ -1.1944, 1.0568, 0.2660 ], "gyro": [ 5.041, -0.876, 2.583 ]`

</details>

<details>
  <summary>Multi-orientation calibration examination from one device</summary>

This is the result of calibrating at all orientations, exporting the calibrations as CSV, and then analysing in Excel.

I swapped around the calibration rows so they were in order x,y,z - down then up.  Then the diff row is the difference of the values for up/down in each orientation.  The error row is the difference in the direction of gravity +2.  The lsbs row is error / (lsb in g) / 2, and if > 0.5 of < 0.5, could indicate that the scale value could be adjusted.

For my MPU6050, I could possibly adjust the Y and Z scales by 1 click to reduce the scale error below 0.5 of an LSB, and get more accuracy in acceleration readings.

I have not tried this yet ....

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Simon/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Simon/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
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

  | ax | ay | az | gx | gy | gz |   | scales lsb
-- | -- | -- | -- | -- | -- | -- | -- | --
Xdown | -0.974 | 0.041 | 0.313 | -7.603 | 1.021 | -1.588 |   | 0.016667
Ydown | -0.032 | -0.948 | 0.277 | -6.75 | 2.818 | -5.919 |   |  
Zdown | 0.048 | -0.024 | -0.704 | -4.655 | 0.778 | -4.587 |   |  
Xup | 1.017 | -0.014 | 0.262 | -4.958 | 0.898 | -2.509 |   |  
Yup | 0.025 | 1.005 | 0.311 | -4.946 | 0.936 | -2.544 |   |  
Zup | 0.02 | 0.009 | 1.317 | -4.947 | 0.919 | -2.541 |   |  
diff x | -1.991 | 0.055 | 0.051 | -2.645 | 0.123 | 0.921 |   |  
diff y | -0.057 | -1.953 | -0.034 | -1.804 | 1.882 | -3.375 |   |  
diff x | 0.028 | -0.033 | -2.021 | 0.292 | -0.141 | -2.046 |   |  
  |   |   |   |   |   |   |   |  
Error | 0.009 | 0.047 | -0.021 |   |   |   |   |  
lsbs | 0.27 | 1.41 | -0.63 |   |   |   |   |  
</body>
</html>

</details>