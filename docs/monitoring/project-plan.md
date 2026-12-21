
# Project plan - Horizon Chasers - BFMC 2027

**Version 2.4 - 20 Dec 2026.** This plan covers the whole competition, from now until the finals in Cluj-Napoca (mid - May 2027 ).
We update it at every report. The next four weeks (14 Dec - 10 Jan) are planned week by week, the rest by month. Every software task is linked to a box of `monitoring/Architecture.md`; mechanical and test-environment tasks are marked as such. Report 1 evidence (plots and CSV logs) is stored in `Project status/project status 1/evidence/`.

## 1. Fixed dates (from the organisers)

| Date (23:59, Romanian time) | What | What the organisers expect |
|---|---|---|
| 21 Dec 2026 | **Report 1** | control the car with the given start-up code |
| 1 Feb 2027 | **Report 2** | link an input to a rough output (e.g. camera to steering) |
| 8 Mar 2027 | **Qualification video** | max 5 min, single continuous run: lane keeping, intersection, stop, crosswalk, priority, parking, highway speed |
| 11 Apr 2027 | **Travel documents request** (latest) | invitation letters, e.g. for visas |
| 12 Apr 2027 | **Report 3** | autonomous features almost complete: complex intersections, reaction to obstacles |
| 16 Apr 2027 | **Travel preparation / Promotional video** | travel details and team promotional video |
| mid-May 2027 | **Finals** (7 days in Cluj-Napoca) | technical run, server map, overall performance |

## 2. Status today (20 Dec 2026)

| Done | In progress | Open points |
|---|---|---|
| Hardware check, image flashed, network, Brain + dashboard, manual driving | Report 1 and its video (to be sent by 21 Dec) | **Straight driving not yet confirmed:** the steering offset fell from 3.37 deg to 1.28 deg, but the 3 m straight-run test (M2) has not been done yet |
| **M1 done on 20 Dec:** second hardware check and mechanical steering alignment, then speed and steering calibration repeated with the dashboard tool. Nucleo firmware flashed | M4a: DataLogger capture on the real car (IMU, speed, commands to CSV); firmware units and empirical scale factors not analysed yet | **Steering curve non-monotonic** between about 5 and 10 deg (PWM goes down while the angle goes up) and rests on only four measured points — must be re-measured and refitted in M2 before C1 regardless of the 0 deg straight-run result |
| Architecture, GitHub organisation repository, project plan (`monitoring/project-plan.md`), Bosch staff invited with read access | - | - |

### What changed since v2.2

| Item | Before (software offset only) | After M1 and new calibration (20 Dec) |
|---|---|---|
| Steering zero offset | 3.37 deg | **1.28 deg** (2.09 deg smaller) |
| Steering limit, left | -14.8 deg | -14.2 deg |
| Steering limit, right | +18.9 deg | +16.4 deg |
| Difference between left and right limit | 4.1 deg | **2.2 deg** (more symmetric) |
| Speed range (read from the plot) | about -60 to +66 cm/s | about -55 to +59 cm/s (measured again, differs slightly) |
| Zero-speed PWM | about 1491 us | about 1492 us |
| M1 (steering mechanics + recalibration) | planned 4-9 Jan | **done 20 Dec** |
| C3a (basic E-stop) | planned 12-19 Jan | planned 4-11 Jan, 8 days earlier (bench-tested independently of M2) |
| Straight-run test + 5-10 deg refit (M2) | blocked by M1 | baseline **4-8 Jan** (21 Dec only as an optional bonus run) |
| Evidence | first calibration plots | three new plots in `Project status/project status 1/evidence/`: steering zero offset, speed, steering |

What did **not** change: the lane-detection chain (M3, P1, P2, P3a, C1) still decides when we can show camera to steering for Report 2 (C1 ends 29 Jan, Report 2 is 1 Feb). The steering chain still has about 11 days of slack before C1 starts (22 Jan).

## 3. Gantt

```mermaid
gantt
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  title BFMC 2027 - team plan
  section Done
  Platform, calibration, repo, architecture        :done, d1, 2026-11-26, 2026-12-20
  section Milestones and breaks
  Report 1 (video, PDF, repo)                      :milestone, r1, 2026-12-21, 0d
  Winter holidays (team break)                     :h1, 2026-12-22, 2027-01-04
  Report 2                                         :milestone, r2, 2027-02-01, 0d
  Qualification video (final takes 2-6 Mar)        :milestone, q1, 2027-03-08, 0d
  Request travel documents (latest)                :milestone, td1, 2027-04-11, 0d
  Report 3                                         :milestone, r3, 2027-04-12, 0d
  Travel prep + promotional video                  :milestone, pv1, 2027-04-16, 0d
  section Platform and mechanics
  M1 Second HW check, steering alignment, recalibration :done, m1, 2026-12-20, 1d
  M2 Straight-run test (3 m) + 5-10 deg curve refit     :m2, 2027-01-04, 5d
  M3 Camera mount, focus, field of view                 :m3, 2027-01-04, 2027-01-06
  M4a IMU + encoder capture (DataLogger)                :active, m4a, 2026-12-18, 2026-12-21
  M4b IMU + encoder analysis and scale factors          :m4b, 2027-01-12, 2027-01-22
  M5 Build test track (lane, intersection, signs)       :m5, 2027-01-04, 2027-01-31
  section Perception
  P1 Record dataset with the dashboard Record      :p1, after m3, 9d
  P2 Lane detection offline on recordings          :p2, 2027-01-08, 2027-01-17
  P3a Lane detection minimal on the car            :crit, p3a, after p2, 5d
  P3b Lane detection tuning, BEV and robustness    :p3b, after p3a, 14d
  P4 Sign + traffic-light dataset                  :p4, 2027-01-18, 2027-02-05
  P5 Sign + traffic-light train and Pi speed test  :p5, 2027-02-01, 2027-02-18
  P6 Sign + traffic-light detector integration     :p6, 2027-02-15, 2027-02-24
  P7 Intersection / stop-line detection            :p7, 2027-02-05, 2027-02-22
  P8 Pedestrian and obstacle detection             :p8, 2027-03-09, 2027-04-06
  section Control and safety
  C3a Basic E-stop / safety watchdog               :c3a, 2027-01-04, 7d
  C1 Lateral controller (lane offset to steering)  :crit, c1, after p3a, 7d
  C2 Longitudinal controller (speed from encoder)  :c2, 2027-01-25, 2027-02-15
  C3b Full safety logic (heartbeat, brake / STOP)  :c3b, 2027-03-09, 2027-03-21
  section Behaviour and planning
  B1 Manoeuvres - stop, lights, crosswalk, priority, highway :crit, b1, 2027-02-15, 2027-02-27
  B2 Parking manoeuvre                             :b2, 2027-02-18, 2027-02-27
  Qualif. integration buffer (incl. weekend 27-28 Feb) :qbuf, 2027-02-27, 2027-03-02
  B3 Complex intersections + obstacle reaction     :crit, b3, 2027-03-15, 2027-04-08
  B4 Localisation fusion (LocSys + odometry + IMU) :b4, 2027-03-09, 2027-04-02
  B5 Path planner on the track graph               :b5, 2027-03-20, 2027-04-18
  section Finals
  F1 Server map - send position, speed, obstacles  :f1, after b4, 18d
  F2 Integration and robustness tests              :f2, 2027-04-20, 2027-05-10
```

## 4. Work packages and acceptance criteria

The criteria are proposals; we confirm them in the team **before** each test. Where a task starts before its predecessor ends, it needs only the first results of the predecessor (marked "first results").

| ID | Task | Architecture box | Owner | Ready when | Needs | Status |
|---|---|---|---|---|---|---|
| M1 | Second hardware check and steering mechanics fix: servo horn centred on its spline, equal tie-rod lengths (toe), no play in the front axle, wheels turn freely; then repeat the dashboard calibration | 5. Actuation (servo, Nucleo) - mechanical task | Mardari Daniel / Sandru Sebastian | calibration repeated, offset noted before/after | - | **done 20 Dec:** offset 3.37 deg to 1.28 deg (section 2) |
| M2 | Straight-run test (3 m along a line, 3 runs, low speed) to validate 0 deg tracking, **plus mandatory re-measurement** of additional points between 5 and 10 deg to refit a monotonic steering curve before C1 | 5. Actuation (servo, Nucleo) - mechanical task | Mardari Daniel / Sandru Sebastian | lateral deviation <= 5 cm in 3 of 3 straight runs (video with ruler), and refitted steering curve is monotonic across full range | M1 (done) | planned **4-8 Jan** (21 Dec optional bonus) |
| M3 | Camera mount height/angle, focus at 0.5, 1 and 2 m, check that the floor 20-30 cm ahead is visible | Camera Process | Plopisan Paul / Serban Teodora | sharp image at 1 m, lane visible in tight curves | - | not started |
| M4a | Capture IMU and encoder logs on the car with DataLogger (18-21 Dec) | DataLogger | Serban Teodora / Negru Alexandra | complete raw CSV logs saved in `Project status/project status 1/evidence/` | DataLogger on car | in progress |
| M4b | Analyse IMU and encoder logs (12-22 Jan); confirm Nucleo firmware units and calibrate empirical scale factors and bias against ground-truth measurements | DataLogger | Negru Alexandra / Sandru Sebastian | tables + plots in `Project status/project status 1/evidence/`, firmware units confirmed and empirical scale factors written down | M4a | not started |
| M5 | Build a test track from the official dimensions: lane, intersection, stop line, crosswalk, parking slot | - (test environment, no software box) | Plopisan Paul / Sandru Sebastian | track on the floor, photo in the repo (the jury looks at the test environment) | - | not started |
| P1 | Record driving data with the dashboard Record button, from the car (starting on taped floor lanes, then on the M5 track) | Camera Process | Serban Teodora / Negru Alexandra | at least 20 min of video in different light, stored on the team drive | M3 | not started |
| P2 | Lane detection v1 on the recordings: region of interest, threshold, sliding window | Lane & Stop-line Detection | Plopisan Paul / Serban Teodora | lane found in at least 95% of the frames of the dataset | P1 (first results) | not started |
| C3a | Basic E-stop / safety watchdog: immediate motor stop on manual trigger or timeout; verify `Brake > Speed/Steer` latch in `Serial Handler (Write)` | Safety Watchdog | Mardari Daniel / Sandru Sebastian | car stops reliably on bench and floor tests before any autonomous steering run | - (bench test first; on-track test after M2) | not started (planned from 4 Jan) |
| P3a | Minimal lane detection on the car, running on the Pi from the shared frame buffer | Lane & Stop-line Detection | Mardari Daniel / Serban Teodora | runs at >= 15 FPS on the Raspberry Pi (provisional target, measured on hardware) | P2 | not started |
| P3b | Lane detection tuning, intrinsic/BEV calibration and robustness (lighting, shadows, tight curves) | Lane & Stop-line Detection | Plopisan Paul / Serban Teodora | stable lane tracking across the full test track | P3a | not started |
| C1 | Controller: lane offset to `SteerMotor`, first with a P term. In January the lane offset goes **directly** from lane detection to the controller (Behaviour Decision is not built yet) | Lateral & Longitudinal Controller | Mardari Daniel / Sandru Sebastian | **Report 2:** car follows a lane for 5 m without crossing the lines | P3a, C3a, M2 | not started |
| C2 | Speed control using the encoder scale factor | Lateral & Longitudinal Controller | Sandru Sebastian / Negru Alexandra | speed within 10% of the target | M4b | not started |
| P4-P6 | Sign and traffic-light detector: collect data, train, measure speed on the Pi, integrate | Sign & Obstacle Detection | Plopisan Paul / Negru Alexandra | stop, crosswalk, priority, parking, highway signs and traffic-light states recognised at 0.5-2 m | P1, M5 (first results) | not started |
| P7 | Intersection / stop-line detection | Lane & Stop-line Detection | Plopisan Paul / Serban Teodora | stop line and intersection detected before the car crosses the line | P2, M5 | not started |
| C3b | Full safety logic: brake or STOP if any component stops sending data (needs the Heartbeat Bus) | Safety Watchdog / Heartbeat Bus | Mardari Daniel / Sandru Sebastian | tested by killing a process during a run | C3a, C1 | not started |
| B1-B2 | Behaviour for stop, traffic light, crosswalk, priority, highway speed and parking | Behaviour Decision | Mardari Daniel / Sandru Sebastian | each manoeuvre completed reliably on the test track and recorded in the qualification video | C1, C2, P6 (first results), P7 | not started |
| P8, B3 | Pedestrian / obstacle detection, complex intersections | Sign & Obstacle Detection, Behaviour Decision | Plopisan Paul / Mardari Daniel | **Report 3:** car stops or reacts safely to static/moving obstacles and completes complex intersections without collisions | B1-B2 | not started |
| B4 | Localisation fusion (LocSys + odometry + IMU) | Localisation Fusion | Serban Teodora / Negru Alexandra | estimated pose matches real track position within <= 15 cm (provisional target) | M4b, C2 | not started |
| B5 | Path planning on the track graph | Path Planner | Serban Teodora / Negru Alexandra | car follows a planned route to a checkpoint | B4, B3 (first results) | not started |
| F1 | Send position, speed and obstacles to the traffic communication server (server map score) | Traffic Comm Process | Negru Alexandra / Serban Teodora | server map matches the real run | B4, P8 (first results) | not started |
| F2 | Full-system integration and robustness tests on the track | Full pipeline | All team | repeated full runs without manual intervention | B5, F1 | not started |

## 5. Next four weeks, week by week

| Week | Goals | Output |
|---|---|---|
| 14-20 Dec | Finish Report 1 (`Project status/project status 1/report-1.pdf`), video, repository, Bosch access (staff invited with read access), SD card backup. **M1 done on 20 Dec:** mechanical steering alignment and new calibration, three new plots in `Project status/project status 1/evidence/`. M4a: DataLogger capture on the real car | Report 1 ready to send, new calibration plots, initial DataLogger CSV logs |
| 21-27 Dec | **Send Report 1 (Monday 21 Dec, before 23:59).** Finish M4a DataLogger capture on the car; optional bonus straight-run check for M2 if time allows (baseline M2 is 4-8 Jan). **22-27 Dec: Winter holidays (team break, no planned tasks)** | Report 1 submitted, complete raw DataLogger logs saved in `Project status/project status 1/evidence/` |
| 28 Dec - 3 Jan | **Winter holidays (team break, no planned tasks)** | - |
| 4-10 Jan | Resume work after break. Complete M3 camera mount/focus/FOV (4-6 Jan) and start P1 dataset recording (from 6 Jan, on taped floor lanes). Start P2 offline lane detection (from 8 Jan). Run M2 (4-8 Jan: 3 m straight-run test + 5-10 deg steering curve refit). Build and bench-test C3a basic E-stop (from 4 Jan). Start M5 test track build (from 4 Jan). (M4b IMU/encoder analysis follows on 12-22 Jan.) | Camera focus photos (0.5/1/2 m), first P1 recordings, M2 video with ruler + monotonic steering curve, C3a started, M5 build started |

## 6. Critical path and dependencies

- `M1 (done) -> M2 -> C1` and `C3a -> C1` : without a straight-driving car, a monotonic steering curve, and a working E-stop we cannot safely show camera-to-steering for Report 2. C3a can be bench-tested independently while M2 runs (4-8 Jan); after M1 this branch has about 11 days of slack before C1 starts.
- `M3 -> P1 -> P2 -> P3a -> C1` : lane detection on the car depends on the camera setup and the recorded dataset (current critical chain for Report 2).
- `P4 -> P5 -> P6 -> B1` : the manoeuvres for the qualification video depend on the sign and traffic-light detector.
- `M4a -> M4b -> C2 -> B1` : speed control needs the empirical encoder scale factor before highway and intersection manoeuvres.
- `M4b -> B4 -> F1 -> F2` and `B4 -> B5 -> F2` : localisation fusion feeds both path planning and the finals server map.

Things that can run in parallel without blocking the immediate critical path: M5 (track), M4b (sensor analysis), P4 (sign/traffic-light dataset), C2 (speed control), C3a/C3b (safety watchdog), and B4 (localisation fusion).

## 7. Risks

| Risk | Effect | What we do |
|---|---|---|
| Car still drifts after alignment (offset is 1.28 deg, not zero; M2 not run yet) | no reliable lane keeping | run M2 (4-8 Jan); if it fails, repeat M1 with a second person measuring and add a small steering trim in the controller as a fallback |
| Steering curve is non-monotonic between 5 and 10 deg and based on only four points | steering command does not match the wanted angle, unstable lane keeping in turns (not caught by a 0 deg straight-run test) | **mandatory** re-measurement of extra points in the 5-10 deg range and curve refit in M2 before C1; keep C1 initially as a low-gain P controller |
| No schedule buffer before Report 2 (C1 ends Fri 29 Jan, deadline Mon 1 Feb) | only the weekend left for filming and writing if on-car lane detection slips | **fallback demo:** demonstrate camera-to-steering on the bench or with the car lifted off the floor, which satisfies the minimum organiser requirement ("link an input to a rough output") |
| Tight integration window before Qualification video (P6 ends 24 Feb, takes start 2 Mar; 27-28 Feb is a weekend) | late integration bugs across perception and manoeuvres | start B1/B2 early using mocked/first-result detections, plan explicit **weekend integration work (27-28 Feb)** plus 1 Mar before final takes, and prioritise required manoeuvres first |
| Detection too slow on the Raspberry Pi | late steering | use the 512x270 stream, simple methods first, measure FPS early on hardware (P3a, P5) |
| Bad light in the room | detection fails | record the dataset in different light, fix camera exposure, use the dashboard brightness/contrast |
| Not enough space for a track | no good qualification video | build the track in modular sections and reserve a larger university room for the continuous qualification run |
| Exams and holidays | people missing | plan owners and replacements, stagger parallel tasks across team members, keep a weekly 30-minute team meeting |
| Battery or hardware damage | lost test days | two charged batteries, SD card image backup after every working version, basic E-stop (C3a) before autonomous tests |

## 8. Change log

| Version | Date | Change |
|---|---|---|
| 1.0 | 10 Dec 2026 | First plan |
| 2.0 | 17 Dec 2026 | Calibration and repository marked done. Added M1/M2 (steering mechanics) after the straight-run test failed. Added M5 (test track), P1 (dataset) and F1 (server map). Weekly plan added |
| 2.1 | 18 Dec 2026 | Split P3 (minimal vs tuning), C3 (early E-stop before autonomous tests) and B4/B5. Converted reports and videos to milestones, added winter break and buffers before deadlines, assigned task owners, aligned dependencies and box names with `monitoring/Architecture.md`, and synced the 4-week breakdown |
| 2.2 | 19 Dec 2026 | Aligned with Report 1 and `monitoring/Architecture.md`: date and status as of 19 Dec, steering calibration marked as not yet verified, Bosch staff "invited" (not yet confirmed), box names identical to the architecture (British spelling), direct lane-offset link to the controller in January, M4 split into capture and analysis, "first results" marked where a task starts before its predecessor ends, travel documents deadline (11 Apr) added |
| 2.3 | 20 Dec 2026 | M1 done (mechanical steering alignment and new calibration): offset 3.37 deg to 1.28 deg, left/right limit difference 4.1 deg to 2.2 deg. M1 marked done, M2 updated with mandatory 5-10 deg steering curve refit, C3a moved to 4-11 Jan (decoupled from M2 for bench testing), added Qualification video to fixed dates and 3-day qualification integration buffer |
| 2.4 | 20 Dec 2026 | Standardised repo paths (`monitoring/project-plan.md`, `monitoring/Architecture.md`/`.pdf`, `Project status/project status 1/report-1.pdf` and `evidence/`). Moved M2 baseline to 4-8 Jan (21 Dec optional bonus), M4b to 12-22 Jan (reassigned to Negru Alexandra / Sandru Sebastian), and C3b to 9-21 Mar (after qualification video) to balance workload. Restored explicit Qualification video criteria, noted weekend work (27-28 Feb) for qualification integration, added bench/lifted-car fallback risk for Report 2, and kept M3 scoped to mount/focus/FOV (moving intrinsic/BEV calibration to P3b) |

