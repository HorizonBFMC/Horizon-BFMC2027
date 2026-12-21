# Analysis: 20261216_203911
Run folder: `calibration/data_calibration/FirstCalibration/datalog_20261216_203911/20261216_203911`

## IMU
- samples: 1145, duration: nan s, mean rate: nan Hz
- mean |a| = 0.152 (IMU units). For a car lying still this should be ~ 1 g; compare with 9.81 (m/s^2) or 1.0 (g) to identify the unit of the sensor output.

|             |   count |     mean |     std |     min |      max |
|:------------|--------:|---------:|--------:|--------:|---------:|
| roll        |    1144 |  -3.4988 |  0.281  |  -4.187 |  -2.25   |
| pitch       |    1144 |   1.6086 |  0.363  |   0.937 |   2.937  |
| yaw         |    1144 | 199.441  | 10.6018 | 175.187 | 210.875  |
| accelx      |    1144 |   0.0644 |  0.135  |   0     |   0.557  |
| accely      |    1144 |   0.0917 |  0.1759 |   0     |   0.947  |
| accelz      |    1144 |   0.0852 |  0.153  |   0     |   0.64   |
| a_magnitude |    1145 |   0.1518 |  0.2631 |   0     |   1.1904 |

## Measured speed / steering
|               |   count |     mean |     std |   min |   max |
|:--------------|--------:|---------:|--------:|------:|------:|
| current_speed |     191 | 116.23   | 150.52  |  -500 |   250 |
| current_steer |     190 |  35.3579 |  77.886 |  -149 |   188 |

## Commands sent
- 182 command records
