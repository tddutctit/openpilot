# Technical Port Design Document: Dito Motors Vehicles

**Version**: 1.0
**Date**: [Current Date]
**Status**: Initial Design - Subject to Revision

## Document Overview

This document provides the technical design and implementation plan for porting openpilot to Dito Motors (五征集团) commercial vehicles. This is the first version focusing on the 奥驰A1 (Aochi A1) light truck, with provisions for future expansion to additional vehicle models including trash cleaning vehicles.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Vehicle Overview](#2-vehicle-overview)
3. [System Architecture](#3-system-architecture)
4. [CAN Bus Analysis](#4-can-bus-analysis)
5. [Implementation Design](#5-implementation-design)
6. [Safety Considerations](#6-safety-considerations)
7. [Testing Strategy](#7-testing-strategy)
8. [Future Vehicle Models](#8-future-vehicle-models)
9. [Appendices](#9-appendices)

---

## 1. Introduction

### 1.1 Purpose

This document describes the technical design for integrating openpilot with Dito Motors commercial vehicles, enabling advanced driver assistance system (ADAS) capabilities including:
- Adaptive Cruise Control (ACC)
- Lane Keeping Assist (LKA)
- Automated steering control
- Speed control

### 1.2 Scope

**Phase 1 (Current Document)**:
- 奥驰A1 (Aochi A1) light commercial truck

**Future Phases**:
- Additional 奥驰 series vehicles
- Trash cleaning vehicles (see Section 8.2)
- Other specialized commercial vehicles

### 1.3 Document Structure

This document is organized to allow easy addition of new vehicle sections. Each vehicle model will have its own section with specific technical details while sharing common architecture and design patterns.

---

## 2. Vehicle Overview

### 2.1 奥驰A1 (Aochi A1) Light Truck

#### 2.1.1 Vehicle Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Vehicle Type** | Light Commercial Truck | |
| **Wheelbase** | 2.85m / 3.28m | Single cab / Extended cab |
| **Mass (Curb)** | ~2000-2500 kg | Estimated, needs verification |
| **Gross Vehicle Weight** | ~3500-4500 kg | With payload |
| **Transmission** | 5-speed manual | |
| **Steering** | Power steering | Required for openpilot |
| **Braking** | Hydraulic with optional ABS | |
| **Engine** | Quanchai 4B1-82C43 / Yunnei D19TCID4 | Multiple engine options |
| **Tires** | 650-16 | Standard configuration |

#### 2.1.2 Safety Features

- **Standard**: Power steering, load-sensing proportional valve
- **Optional**: ABS, air conditioning, electric windows, reverse camera
- **Safety Rating**: Meets ECE regulations (front impact, roof crush)

#### 2.1.3 CAN Bus Architecture

**Status**: To be determined through analysis
- Expected: Standard CAN 2.0 (ISO 11898)
- Bus speed: 500 kbps (typical)
- Bus count: 1-3 buses (to be confirmed)
- OBD-II: Standard OBD-II port available

---

## 3. System Architecture

### 3.1 OpenPilot Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    OpenPilot System                      │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────┐ │
│  │   Modeld     │───▶│  Controlsd   │───▶│   Card   │ │
│  │ (Vision AI)  │    │  (Planning)  │    │ (CAN I/O)│ │
│  └──────────────┘    └──────────────┘    └──────────┘ │
│         │                    │                  │        │
│         └────────────────────┴──────────────────┘        │
│                           │                              │
│                    ┌──────▼──────┐                      │
│                    │   Panda     │                       │
│                    │  (Safety)   │                       │
│                    └──────┬──────┘                      │
│                           │                              │
└───────────────────────────┼──────────────────────────────┘
                            │
                    ┌───────▼────────┐
                    │  Vehicle CAN   │
                    │     Bus(es)    │
                    └────────────────┘
```

### 3.2 Vehicle Integration Points

#### 3.2.1 CAN Bus Interface
- **Hardware**: Comma 4 (CUATRO) device with Panda interface
- **Connection**: OBD-II port or direct CAN bus tap
- **Protocol**: CAN 2.0 (ISO 11898) with CAN FD support
- **Safety**: Panda firmware enforces safety limits

#### 3.2.1.1 Comma 4 (CUATRO) Hardware Specifications

**Hardware Type**: `HW_TYPE_CUATRO` (0x0a)

**Key Features**:
- **Architecture**: H7-based device (STM32H7)
- **CAN Support**:
  - Standard CAN 2.0 (ISO 11898)
  - CAN FD support (`has_canfd = true`) for higher bandwidth
  - Multiple CAN buses
- **Cooling**: Enhanced fan system with max RPM 12,500 (higher than previous generations)
- **Harness**: Full harness support with SBU1/SBU2 configuration
- **OBD-II**: Supported for vehicle connection
- **Power**: Vehicle 12V system via harness

**Advantages for Light Truck Application**:
- CAN FD support enables higher bandwidth for complex vehicle systems
- Enhanced fan cooling suitable for commercial vehicle environments
- Robust harness system for industrial applications
- Multiple CAN bus support for complex vehicle architectures

#### 3.2.2 Control Interfaces

**Steering Control**:
- Type: Torque-based (expected) or Angle-based
- Interface: CAN message to EPS (Electric Power Steering)
- Limits: To be determined from vehicle testing

**Longitudinal Control**:
- Method: TBD (ACC override, direct throttle/brake, or stock ACC)
- Interface: CAN messages to engine/brake controllers
- Capability: Depends on vehicle systems

**Vehicle State Reading**:
- Speed: Wheel speed sensors or CAN message
- Steering angle: Steering angle sensor
- Pedals: Brake/gas pedal sensors
- Gear: Transmission position sensor

### 3.3 Software Components

#### 3.3.1 OpenPilot Components (opendbc repository)

```
opendbc/car/aochi/
├── __init__.py              # Package initialization
├── values.py                 # Vehicle specs, constants, platform config
├── fingerprints.py          # CAN fingerprinting data
├── interface.py             # CarInterface implementation
├── carstate.py              # CAN message parsing → CarState
├── carcontroller.py         # CarControl → CAN messages
├── aochican.py              # CAN message packing helpers
└── radar_interface.py       # Radar parsing (if applicable)
```

#### 3.3.2 Safety Components (opendbc/safety)

```
opendbc/safety/modes/
└── aochi.h                  # Safety validation code (C)
```

---

## 4. CAN Bus Analysis

### 4.1 Analysis Methodology

1. **Data Collection**:
   - Connect CAN logger to vehicle
   - Record driving scenarios:
     - Normal driving
     - Steering maneuvers
     - Braking events
     - Acceleration events
     - Cruise control (if available)
   - Collect 10+ minutes of diverse driving data

2. **Message Identification**:
   - Identify message IDs for:
     - Vehicle speed
     - Steering angle/torque
     - Brake pedal
     - Gas pedal
     - Gear position
     - Cruise control state
     - Warning/error messages

3. **Signal Extraction**:
   - Determine signal bit positions
   - Calculate scaling factors
   - Identify units (kph, degrees, etc.)
   - Find checksums/counters if present

4. **Control Messages**:
   - Identify messages that can be sent to control:
     - Steering
     - Throttle/brake
     - Cruise control buttons

### 4.2 Expected CAN Messages (To Be Confirmed)

#### 4.2.1 Vehicle State Messages

| Message ID | Name | Frequency | Purpose | Bus |
|------------|------|-----------|---------|-----|
| TBD | WHEEL_SPEEDS | 100 Hz | Vehicle speed | 0 |
| TBD | STEER_ANGLE | 100 Hz | Steering angle | 0 |
| TBD | STEER_TORQUE | 100 Hz | Driver torque | 0 |
| TBD | BRAKE_STATUS | 50 Hz | Brake pedal | 0 |
| TBD | GAS_PEDAL | 50 Hz | Throttle position | 0 |
| TBD | GEAR_POSITION | 10 Hz | Transmission gear | 0 |

#### 4.2.2 Control Messages

| Message ID | Name | Frequency | Purpose | Bus |
|------------|------|-----------|---------|-----|
| TBD | STEER_CMD | 100 Hz | Steering command | 0 |
| TBD | ACC_CMD | 50 Hz | Acceleration command | 0 |
| TBD | CRUISE_BTNS | 10 Hz | Cruise buttons | 0 |

### 4.3 DBC File Structure

**File**: `opendbc/can/dbc_files/aochi_a1.dbc`

```dbc
VERSION "1.0"

BO_ 100 WHEEL_SPEEDS: 8 ECU_NAME
 SG_ WHEEL_SPEED_FL : 0|16@1+ (0.01,0) [0|655.35] "kph" RECEIVER
 SG_ WHEEL_SPEED_FR : 16|16@1+ (0.01,0) [0|655.35] "kph" RECEIVER
 SG_ WHEEL_SPEED_RL : 32|16@1+ (0.01,0) [0|655.35] "kph" RECEIVER
 SG_ WHEEL_SPEED_RR : 48|16@1+ (0.01,0) [0|655.35] "kph" RECEIVER

BO_ 200 STEER_CMD: 8 ECU_NAME
 SG_ STEER_TORQUE_CMD : 0|16@1- (1,0) [-2048|2047] "" RECEIVER
 SG_ STEER_REQUEST : 16|1@1+ (1,0) [0|1] "" RECEIVER
 SG_ COUNTER : 18|2@1+ (1,0) [0|3] "" RECEIVER
 SG_ CHECKSUM : 56|8@1+ (1,0) [0|255] "" RECEIVER

[... Additional messages to be added based on analysis ...]
```

---

## 5. Implementation Design

### 5.1 Platform Configuration

**File**: `opendbc/car/aochi/values.py`

```python
from opendbc.car import Bus, CarSpecs, PlatformConfig, Platforms
from opendbc.car.common.conversions import Conversions as CV

# Vehicle specifications
@dataclass(frozen=True, kw_only=True)
class AochiCarSpecs(CarSpecs):
    mass: float = 2200.0  # kg, curb weight (to be verified)
    wheelbase: float = 2.85  # meters (single cab)
    steerRatio: float = 15.0  # to be determined
    centerToFrontRatio: float = 0.44
    minSteerSpeed: float = 0.0  # m/s
    minEnableSpeed: float = 0.0  # m/s (if stop-and-go capable)
    tireStiffnessFactor: float = 1.0  # may need tuning

# Platform configuration
class CAR(Platforms):
    AOCHI_A1 = AochiPlatformConfig(
        [AochiCarDocs("Aochi A1 Light Truck")],
        AochiCarSpecs()
    )
```

### 5.2 Car Interface Design

**File**: `opendbc/car/aochi/interface.py`

Key responsibilities:
- Configure safety model
- Set steering control type (torque vs angle)
- Configure longitudinal control capabilities
- Set speed limits and enable conditions
- Configure lateral tuning parameters

### 5.3 Car State Parser

**File**: `opendbc/car/aochi/carstate.py`

Parses CAN messages to extract:
- Vehicle speed and acceleration
- Steering angle and rate
- Driver steering torque
- Brake and gas pedal states
- Gear position
- Cruise control state
- Door/seatbelt status
- Fault conditions

### 5.4 Car Controller

**File**: `opendbc/car/aochi/carcontroller.py`

Converts openpilot commands to CAN:
- Steering torque/angle commands
- Acceleration/brake commands
- Cruise control button presses
- Rate limiting and safety checks

### 5.5 Safety Code Design

**File**: `opendbc/safety/modes/aochi.h`

Safety functions:
- `aochi_rx_hook()`: Monitor vehicle state, detect driver inputs
- `aochi_tx_hook()`: Validate control commands before transmission
- `aochi_init()`: Configure allowed RX/TX messages

Safety limits:
- Maximum steering torque/rate
- Maximum acceleration/deceleration
- Driver override detection
- Fault condition handling

---

## 6. Safety Considerations

### 6.1 Safety Model Requirements

1. **Steering Limits**:
   - Maximum torque: TBD (typically 800-1500 units)
   - Rate limits: Prevent sudden changes
   - Driver override: Detect and allow driver input

2. **Longitudinal Limits**:
   - Maximum acceleration: TBD
   - Maximum deceleration: TBD
   - Speed limits: Respect vehicle capabilities

3. **Fault Detection**:
   - CAN bus timeouts
   - Invalid message data
   - Sensor failures
   - System malfunctions

### 6.2 Safety Validation

- Unit tests for safety code
- Hardware-in-the-loop testing
- Extensive road testing
- Edge case validation
- Failure mode analysis

### 6.3 Compliance

- Follow openpilot safety model
- ISO 26262 considerations (where applicable)
- Local vehicle safety regulations
- Insurance and liability considerations

---

## 7. Testing Strategy

### 7.1 Development Testing

1. **Static Analysis**:
   - Code linting and type checking
   - Interface validation tests
   - Signal name verification

2. **Unit Testing**:
   - CAN message parsing tests
   - Control command generation tests
   - Safety code validation tests

3. **Simulation Testing**:
   - CAN log replay
   - Route-based testing
   - Scenario testing

### 7.2 Vehicle Testing

1. **Basic Functionality**:
   - CAN bus communication
   - Message parsing accuracy
   - Control command transmission

2. **Safety Validation**:
   - Steering limits enforcement
   - Driver override detection
   - Fault condition handling
   - Emergency stop procedures

3. **Performance Testing**:
   - Steering response
   - Acceleration/braking response
   - System latency
   - Stability under various conditions

4. **Endurance Testing**:
   - Extended driving sessions
   - Various road conditions
   - Different load conditions
   - Weather conditions

### 7.3 Test Routes

- Highway driving
- City driving
- Parking lots
- Various speed ranges
- Different road surfaces

---

## 8. Future Vehicle Models

### 8.1 Additional 奥驰 Series Vehicles

The same technical approach can be applied to other 奥驰 series vehicles:
- 奥驰V系 (Aochi V Series)
- 奥驰M系 (Aochi M Series)
- 奥驰T系 (Aochi T Series)
- 奥驰D系 (Aochi D Series)
- 奥驰X系 (Aochi X Series)

**Approach**:
- Reuse common components where possible
- Vehicle-specific configurations in `values.py`
- Shared safety code with vehicle-specific parameters

### 8.2 Trash Cleaning Vehicle Port

**Status**: Planned for future version

#### 8.2.1 Vehicle Overview
- **Vehicle Type**: Specialized commercial vehicle for waste management
- **Use Case**: Municipal and commercial waste collection
- **Operating Environment**: Urban and suburban areas, frequent stops

#### 8.2.2 Technical Considerations

**Similarities to A1**:
- Likely shares base platform/chassis
- Similar CAN bus architecture
- Common steering/braking systems

**Differences**:
- Additional body control systems
- Hydraulic system controls (if applicable)
- Different operating patterns (frequent stops)
- Potentially different safety requirements

#### 8.2.3 Implementation Approach

1. **Leverage A1 Port**:
   - Reuse CAN message definitions where applicable
   - Share safety code framework
   - Common interface patterns

2. **Vehicle-Specific Adaptations**:
   - Additional CAN messages for specialized systems
   - Modified control parameters for operating patterns
   - Enhanced safety considerations for urban operation

3. **Development Timeline**:
   - Estimated 2-3 months after A1 completion
   - Faster due to shared components
   - Focus on vehicle-specific differences

#### 8.2.4 Technical Details

*[To be added in future version]*

- Vehicle specifications
- CAN bus analysis
- Control system requirements
- Safety considerations
- Testing requirements

### 8.3 Agricultural Three-Wheeled Vehicle (农用三轮车) Port

**Status**: Under evaluation - requires feasibility study and market assessment

#### 8.3.1 Vehicle Overview
- **Vehicle Type**: Agricultural three-wheeled vehicle for farming and rural transportation
- **Use Case**: Agricultural operations, rural transportation, farming equipment transport
- **Operating Environment**: Rural roads, farm fields, low-speed operation
- **Market**: Large agricultural vehicle market in China

#### 8.3.2 Technical Considerations

**Unique Challenges**:
- **Three-Wheel Dynamics**: Different vehicle dynamics compared to four-wheeled vehicles
  - Different stability characteristics
  - Different steering behavior
  - Potentially different control requirements
- **Lower Speed Operation**: Typically operates at lower speeds than commercial trucks
  - May require different control algorithms
  - Lower speed limits for ADAS activation
- **Agricultural Use Cases**: Specific requirements for farming operations
  - Field operation considerations
  - Load variations (empty vs. loaded)
  - Rough terrain handling
- **Simpler Systems**: May have simpler control systems than commercial trucks
  - Potentially easier integration
  - Fewer complex subsystems

**Similarities to A1**:
- Likely similar CAN bus architecture (if equipped)
- Basic steering/braking principles
- Similar safety requirements

#### 8.3.3 Feasibility Assessment Required

**Technical Evaluation Needed**:
1. **CAN Bus Analysis**:
   - Determine if vehicle has CAN bus
   - Identify available control interfaces
   - Assess message complexity
2. **Control System Assessment**:
   - Steering system type and capabilities
   - Brake system integration possibilities
   - Throttle control options
3. **Vehicle Dynamics**:
   - Three-wheel vehicle stability analysis
   - Control algorithm adaptations needed
   - Safety limit considerations
4. **Market Analysis**:
   - Market demand for ADAS in agricultural vehicles
   - Cost-benefit analysis
   - Regulatory requirements for agricultural vehicles

#### 8.3.4 Potential Implementation Approach

*[To be determined after feasibility study]*

**If Feasible**:
1. **Leverage Existing Ports**:
   - Adapt A1 port components where applicable
   - Modify control algorithms for three-wheel dynamics
   - Customize safety parameters

2. **Vehicle-Specific Adaptations**:
   - Three-wheel stability control
   - Lower speed operation parameters
   - Agricultural use case optimizations
   - Simplified control interfaces (if applicable)

3. **Development Considerations**:
   - May require specialized vehicle dynamics modeling
   - Different testing requirements (farm fields, rural roads)
   - Agricultural operator training needs

#### 8.3.5 Technical Details

*[To be added after feasibility study completion]*

- Vehicle specifications
- CAN bus analysis (if applicable)
- Control system requirements
- Vehicle dynamics analysis
- Safety considerations
- Testing requirements
- Market assessment results

---

## 9. Appendices

### 9.1 CAN Bus Analysis Tools

- **Cabana**: CAN message viewer and analyzer
- **CANoe/CANalyzer**: Professional CAN analysis tools
- **Python-can**: Python CAN bus library
- **Wireshark**: Network protocol analyzer (CAN support)

### 9.2 Development Tools

- **OpenPilot Tools**:
  - `tools/cabana/`: CAN log viewer
  - `tools/car_porting/`: Porting utilities
  - `tools/lib/route.py`: Route data access

- **Testing Tools**:
  - `selfdrive/car/tests/`: Interface tests
  - `opendbc/safety/tests/`: Safety tests
  - `tools/car_porting/test_car_model.py`: Route-based testing

### 9.3 Reference Documentation

- OpenPilot Car Porting Guide: https://docs.comma.ai/car-porting/
- OpenPilot Architecture: https://docs.comma.ai/
- CAN Standards: ISO 11898, SAE J1939
- Safety Standards: ISO 26262

### 9.4 Glossary

- **ACC**: Adaptive Cruise Control
- **ADAS**: Advanced Driver Assistance System
- **CAN**: Controller Area Network
- **DBC**: Database Container (CAN message definition file)
- **EPS**: Electric Power Steering
- **LKA**: Lane Keeping Assist
- **OBD**: On-Board Diagnostics

### 9.5 Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Author] | Initial version - Aochi A1 design |

---

## Document Status

**Current Version**: 1.1
**Last Updated**: [Current Date]
**Changes**: Added Comma 4 (CUATRO) hardware specifications and model adaptation details
**Next Review**: After CAN bus analysis completion
**Next Version**: 1.2 (to include CAN analysis results)

## 10. Comma 4 Hardware Integration

### 10.1 Hardware Setup

1. **Device Installation**:
   - Install Comma 4 device in vehicle
   - Connect via OBD-II port or direct CAN tap
   - Mount cameras (main + wide angle)
   - Configure harness for vehicle-specific wiring

2. **Software Configuration**:
   - Enable CUATRO hardware detection
   - Configure CAN bus speeds (500 kbps standard, CAN FD if needed)
   - Set up safety parameters in Panda firmware
   - Configure vehicle-specific parameters in openpilot

### 10.2 Hardware Capabilities

**Comma 4 Advantages**:
- Latest hardware generation with enhanced capabilities
- CAN FD support for complex vehicle systems
- Enhanced cooling for commercial vehicle environments
- Robust harness system for industrial applications
- Future-proof for additional features

### 10.3 Integration Considerations

- Light trucks may have different CAN bus architectures than passenger vehicles
- Higher payload variations may require robust thermal management
- Commercial vehicle operating environments (dust, vibration) need consideration
- Camera positioning may need adjustment for higher vehicle height

---

## 10. Comma 4 Hardware Integration

### 10.1 Hardware Setup

1. **Device Installation**:
   - Install Comma 4 device in vehicle
   - Connect via OBD-II port or direct CAN tap
   - Mount cameras (main + wide angle)
   - Configure harness for vehicle-specific wiring

2. **Software Configuration**:
   - Enable CUATRO hardware detection
   - Configure CAN bus speeds (500 kbps standard, CAN FD if needed)
   - Set up safety parameters in Panda firmware
   - Configure vehicle-specific parameters in openpilot

### 10.2 Hardware Capabilities

**Comma 4 Advantages**:
- Latest hardware generation with enhanced capabilities
- CAN FD support for complex vehicle systems
- Enhanced cooling for commercial vehicle environments
- Robust harness system for industrial applications
- Future-proof for additional features

### 10.3 Integration Considerations

- Light trucks may have different CAN bus architectures than passenger vehicles
- Higher payload variations may require robust thermal management
- Commercial vehicle operating environments (dust, vibration) need consideration
- Camera positioning may need adjustment for higher vehicle height

---

**End of Document**
