# Horizon Chasers – BFMC 2027

Fork of the official Bosch Brain code, with our additions. Reports, plan and
architecture are in `docs/`; the Nucleo firmware is in
[Horizon-Embedded_Platform-2027](https://github.com/HorizonBFMC/Horizon-Embedded_Platform-2027).

## Reports

| Report | Deadline | Document | Video |
|---|---|---|---|
| Report 1 | 21 Dec 2026 | [Raport December.pdf](<docs/project status/project status 1/Raport December.pdf>) | [progress-video-1.txt](<docs/project status/project status 1/progress-video-1.txt>) |

## Where things are

| What | Where |
|---|---|
| Project plan | [docs/monitoring/project-plan.md](docs/monitoring/project-plan.md) |
| Architecture | [docs/monitoring/Architecture.md](docs/monitoring/Architecture.md) |
| DataLogger (IMU, speed, commands → CSV) | `src/analytics/DataLogger/`, started from `main.py` |
| Log files on the car | `runtime/temp/datalogs/<YYYYmmdd_HHMMSS>/imu.csv, speed.csv, commands.csv` |
| Download logs from the dashboard | Settings → Data Logs (`src/dashboard/components/datalogs.py`) |
| Plots from the logs | `tools/analyze_logs.py` |
| Calibration plots and logs | `calibration/data_calibration/FirstCalibration/`, `SecondCalibration/` |

## Sprint 1 (26 Nov – 20 Dec 2026), as in Report 1

| Activity | Result | Evidence in this repo |
|---|---|---|
| Brain + dashboard on the car, manual driving | done | video (Report 1) |
| First calibration (16 Dec) | offset 3.37°, limits −14.8° / +18.9° | `calibration/data_calibration/FirstCalibration/` |
| Mechanical alignment + second calibration (20 Dec) | offset 1.28°, limits −14.2° / +16.4° | `calibration/data_calibration/SecondCalibration/` |
| DataLogger + log download from the dashboard | written, validation ongoing | `src/analytics/DataLogger/`, `datalogs.py` |
| Architecture, project plan, repository | done | `docs/monitoring/` |

| Before last calibration we accidentally disconected IMU that why Graph is missing.