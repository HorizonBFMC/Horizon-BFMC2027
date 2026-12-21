# Analysis: 20261216_174545
Run folder: `calibration/data_calibration/FirstCalibration/datalog_20261216_174545/20261216_174545`

## IMU
- samples: 47505, duration: nan s, mean rate: nan Hz
- mean |a| = 0.556 (IMU units). For a car lying still this should be ~ 1 g; compare with 9.81 (m/s^2) or 1.0 (g) to identify the unit of the sensor output.

|             |   count |     mean |      std |     min |     max |
|:------------|--------:|---------:|---------:|--------:|--------:|
| roll        |   47504 |  -3.5512 |   3.0612 | -48.187 |  33.437 |
| pitch       |   47504 |   1.3926 |   4.4968 | -39.75  | 100.5   |
| yaw         |   47504 | 125.184  | 111.311  |   0     | 359.937 |
| accelx      |   47504 |   0.1279 |   0.5474 |  -2.801 |   4.789 |
| accely      |   47504 |  -0.115  |   1.2014 | -15.302 |   2.553 |
| accelz      |   47504 |  -0.1051 |   1.2497 | -13.477 |   5.087 |
| a_magnitude |   47505 |   0.5557 |   1.7426 |   0     |  15.762 |

## Measured speed / steering
|               |   count |    mean |     std |   min |   max |
|:--------------|--------:|--------:|--------:|------:|------:|
| current_speed |     683 | 58.4919 | 251.552 |  -500 |   500 |
| current_steer |     682 | -3.4443 | 103.344 |  -250 |   250 |

## Commands sent
- 624 command records
