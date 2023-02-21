# MPU6050 Calibration registers - including Fine Scale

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

<details>
  <summary>Example offsets from one device</summary>

All values in g or dps (degrees per second).

factory hardware offsets: `{ acc: [ -1.208984375, 1.068359375, 0.53125 ], gyro: [ 0, 0, 0 ] }` (unscaled g)

factory hardware scaling: `{ acc: [ 1.07815, 1.10941, 1.17193 ] }` (ratios, read scale factors)

uncorrected bias (true scaled g, includes gravity on z): `"acc": [-0.0156, 0.0127, 1.3109], "gyro": [ -5.041, 0.876, -2.583 ]`

Calibration values required (unscaled g): `"acc": [ -1.1944, 1.0568, 0.2660 ], "gyro": [ 5.041, -0.876, 2.583 ]`

</details>


