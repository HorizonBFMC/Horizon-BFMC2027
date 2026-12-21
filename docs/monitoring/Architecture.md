# Architecture - Horizon Chasers - BFMC 2027

**Version 2.4 - 20 Dec 2026.** Grey boxes are Bosch code, green boxes are finished team work, yellow dashed boxes are planned. Target dates on the boxes match `monitoring/project-plan.md`.

*Routing note:* Arrows show logical data flow. Unless marked `bypass GW` or zero-copy via `SharedFrameBuffer`, inter-process messages are routed through `Gateway Process`.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 40, "padding": 16}}}%%
flowchart TB
  subgraph LEG["Legend"]
    direction LR
    L1["Bosch Code"]:::bosch
    L2["Team tool finished<br/>(validation pending)"]:::team
    L3["Planned"]:::plan
    L4["Arrows = logical flow<br/>(via Gateway unless marked<br/>bypass or zero-copy)"]:::note
  end

  subgraph EXT["External & Hardware"]
    PCAM["Pi Camera"]:::bosch
    NUC["STM32 Nucleo<br/>(Motors, Servo, IMU)<br/>HW timeout: stop if no cmds"]:::bosch
    MAP["Track Map<br/>(GraphML)"]:::bosch
    LOCSYS["LocSys Server<br/>(V2X)"]:::bosch
    UI["Angular Dashboard<br/>(:4200)"]:::bosch
  end

  subgraph CORE["Brain Core & Supervisors"]
    GW["Gateway Process<br/>(Critical > Warning > General)<br/>Config | Log"]:::bosch
    SFB["SharedFrameBuffer<br/>(Zero-copy frames)"]:::bosch
    SM["System State Machine<br/>(DEFAULT / AUTO /<br/>MANUAL / STOP)"]:::bosch
    DASH["Dashboard Process<br/>(Flask + Socket.IO :5005)"]:::bosch
  end

  subgraph SENS["1. Sensing & Input"]
    CAM["Camera Process<br/>(mainCamera /<br/>serialCamera)"]:::bosch
    SHR["Serial Handler (Read)<br/>(ImuData, CurrentSpeed,<br/>CurrentSteer, Battery, Alive)"]:::bosch
    TCOM["Traffic Comm Process<br/>(WSS Client)"]:::bosch
    LOG["DataLogger<br/>[Tool done | Capture: Dec 2026<br/>Analysis: Jan 2027]<br/>(CSV: IMU, Speed, Steer, Cmds)"]:::team
  end

  subgraph PERC["2. Perception & Localisation"]
    LANE["Lane & Stop-line Detection<br/>[Jan 2027: Min | Feb 2027: Full]<br/>(Offset, Heading, Stop-line,<br/>Intersection)"]:::plan
    SIGN["Sign & Obstacle Detection<br/>[Feb 2027: Signs/Lights<br/>Apr 2027: Obstacles]<br/>(Signs, Lights, Pedestrians)"]:::plan
    LFUSE["Localisation Fusion<br/>[Mar-Apr 2027]<br/>(Odometry + IMU + LocSys)<br/>(Pose)"]:::plan
  end

  subgraph BEH["3. Behaviour & Motion Planning"]
    PATH["Path Planner<br/>[Target: Apr 2027]<br/>(Global & Local Waypoints)"]:::plan
    DEC["Behaviour Decision<br/>[Feb-Mar 2027: Qualif.<br/>Apr 2027: Full]<br/>(Lane, Stop, Crosswalk,<br/>Park, Intersections)"]:::plan
  end

  subgraph CTRL["4. Vehicle Control & Safety"]
    CTRLR["Lateral & Longitudinal<br/>Controller<br/>[Jan 2027: Lat | Feb 2027: Long]<br/>(PID / Pure Pursuit)"]:::plan
    HB["Heartbeat Bus<br/>[Target: Mar 2027]<br/>(Process liveness pings)"]:::plan
    SAFE["Safety Watchdog<br/>[Jan 2027: Basic E-stop<br/>Mar 2027: Full + Heartbeat]<br/>(Watchdog, Serial/Battery)"]:::plan
  end

  subgraph ACT["5. Actuation"]
    SHW["Serial Handler (Write)<br/>(SpeedMotor, SteerMotor,<br/>Brake, KL)<br/>Brake > Speed/Steer<br/>(verify latch in C3a)"]:::bosch
  end

  %% Hardware & Core connections
  PCAM --> CAM --> SFB
  NUC -- "ImuData, Speed,<br/>Steer, Battery, Alive" --> SHR
  SHW -- "Speed, Steer,<br/>Brake, KL" --> NUC
  LOCSYS <--> TCOM
  UI <--> DASH
  DASH <--> GW
  SM -- "StateChange (Critical)" --> GW
  GW -. "StateChange<br/>(broadcast)" .-> DEC
  GW -. "StateChange<br/>(broadcast)" .-> CTRLR
  GW -- "Manual Speed, Steer<br/>(MANUAL mode)" --> SHW

  %% Sensing to Perception, Control feedback & Logging
  SFB -- "serialCamera (512x270)" --> LANE & SIGN
  SHR -- "ImuData, CurrentSpeed" --> LFUSE
  SHR -- "CurrentSpeed, CurrentSteer<br/>(feedback)" --> CTRLR
  SHR -- "Speed, Steer, IMU" --> LOG
  SHR -- "Alive, Battery" --> SAFE
  GW -- "Drive Cmds<br/>(Manual & Auto)" --> LOG
  TCOM -- "Location" --> LFUSE

  %% Perception to V2X & Behaviour
  LFUSE -- "Pose / Speed" --> PATH & DEC & TCOM
  SIGN -- "DetectedObjects" --> DEC
  SIGN -- "Obstacles (server map)" --> TCOM
  LANE -- "LaneInfo" --> DEC
  LANE -- "Lateral offset, heading<br/>(direct link in Jan 2027)" --> CTRLR
  MAP --> PATH
  PATH -- "Route / Waypoints" --> DEC

  %% Behaviour to Control & Actuation
  DEC -- "Target Speed / Maneuver" --> CTRLR
  CTRLR -- "SpeedMotor, SteerMotor<br/>(AUTO mode)" --> SHW

  %% Safety & Heartbeat Bus
  CAM & SHR & LANE & SIGN & LFUSE & PATH & DEC & CTRLR -. "Heartbeat" .-> HB
  HB -- "Liveness / Timeouts" --> SAFE
  SAFE -- "Brake (Critical,<br/>top priority)" --> SHW
  SAFE -- "Request STOP" --> SM

  %% Debug overlay (non-critical, bypass Gateway)
  LANE & DEC & SIGN -. "Debug telemetry<br/>(non-critical, bypass GW)" .-> DASH

  classDef bosch fill:#e6e6e6,stroke:#666,color:#000
  classDef team fill:#c8f0c8,stroke:#2d7a2d,color:#000
  classDef plan fill:#fff9c4,stroke:#b59f00,stroke-dasharray: 5 5,color:#000
  classDef note fill:#f9f9f9,stroke:#999,stroke-dasharray: 2 2,color:#333
```

## Box to task map

| Box | Project plan task | Target |
|---|---|---|
| DataLogger | M4a (capture), M4b (analysis) | capture Dec 2026, analysis until 22 Jan 2027 |
| Camera Process | M3, P1 | Jan 2027 |
| Lane & Stop-line Detection | P2, P3a, P3b, P7 | min Jan, full Feb 2027 |
| Safety Watchdog | C3a (E-stop), C3b (full) | Jan / Mar 2027 |
| Heartbeat Bus | C3b | Mar 2027 |
| Lateral & Longitudinal Controller | C1 (lateral), C2 (longitudinal) | Jan / Feb 2027 |
| Sign & Obstacle Detection | P4-P6 (signs, lights), P8 (obstacles) | Feb / Apr 2027 |
| Behaviour Decision | B1, B2 (qualification), B3 (full) | Feb-Mar / Apr 2027 |
| Localisation Fusion | B4 | Mar-Apr 2027 |
| Path Planner | B5 | Apr 2027 |
| Traffic Comm Process | F1 (position, speed, obstacles to the server map) | Apr 2027 |
| 5. Actuation (servo, Nucleo) | M1, M2 (mechanical, no software box) | M1 done 20 Dec 2026; M2 4-8 Jan 2027 (21 Dec optional bonus) |