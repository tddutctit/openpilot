# Light Truck ADAS L2 Support

## Overview

This document describes the openpilot support for light trucks, specifically Wuzheng Group (五征集团) vehicles, using Comma 4 (CUATRO) hardware for ADAS L2 features.

## Hardware Requirements

### Comma 4 (CUATRO) Hardware

The Comma 4 device is the recommended hardware platform for light truck support:

- **Hardware Type**: `HW_TYPE_CUATRO` (0x0a)
- **Architecture**: H7-based device (STM32H7)
- **CAN Support**:
  - Standard CAN 2.0 (ISO 11898)
  - CAN FD support for higher bandwidth
  - Multiple CAN buses
- **Cooling**: Enhanced fan system (max 12,500 RPM) suitable for commercial vehicle environments
- **Harness**: Full harness support with SBU1/SBU2 configuration
- **OBD-II**: Supported for vehicle connection

### Comma 4 Detailed System Specifications

#### Main Processing Unit
- **SoC**: Snapdragon 845 class compute (high-performance SoC)
- **MCU**: STM32H7 series microcontroller for safety-critical functions
- **Memory**: High-speed RAM for real-time processing
- **Storage**: Flash storage for firmware and logs

#### Sensor Suite
- **Vision System**: Triple-camera 360° vision system
  - Main forward-facing camera
  - Wide-angle camera for extended field of view
  - Driver-facing camera for driver monitoring
- **GPS**: Built-in high-precision GPS module
- **IMU**: Inertial measurement unit for vehicle motion sensing

#### Connectivity
- **LTE**: Built-in cellular connectivity for remote updates and data logging
- **Wi-Fi**: Wireless connectivity for local configuration and updates
- **USB**: USB interface for debugging and development

#### Display & Interface
- **Display**: OLED display (~1.9 inch) integrated
- **LED Indicators**: Status LEDs for system state indication
- **Audio**: Sound codec support for alerts and notifications

#### Mechanical Design
- **Size**: Approximately 1/5 the size of Comma 3X
- **Mounting**: Designed to mount behind rearview mirror
- **Thermal Management**: Enhanced cooling system with fan (max 12,500 RPM)
- **Build Quality**: Industrial-grade construction for commercial vehicle environments

#### Power System
- **Input**: Vehicle 12V system via harness
- **Power Management**: Advanced power management with voltage/current monitoring
- **AVDD**: 1800mV analog supply voltage

#### CAN Bus Interface (Panda)
- **CAN Controllers**: Multiple CAN FD controllers
- **Transceivers**: 4 CAN transceivers with individual enable control
- **Bus Support**: Up to 4 CAN buses simultaneously
- **Safety**: Hardware-level safety enforcement

### Component Breakdown

#### Core Components
1. **Main Board**
   - Snapdragon 845 SoC
   - STM32H7 MCU
   - Power management ICs
   - Memory modules

2. **Camera Modules**
   - Main camera module
   - Wide-angle camera module
   - Driver monitoring camera module
   - Image signal processors (ISP)

3. **Connectivity Modules**
   - LTE modem
   - Wi-Fi/Bluetooth module
   - GPS module

4. **CAN Interface Board (Panda)**
   - STM32H7 microcontroller
   - CAN FD transceivers (4x)
   - OBD-II connector interface
   - Harness connectors

5. **Mechanical Components**
   - Enclosure/housing
   - Mounting bracket
   - Fan assembly
   - Heat sink/thermal management

6. **Accessories**
   - Vehicle-specific harness
   - OBD-II cable
   - Mounting hardware
   - Power cables

### Cost Analysis

#### Comma 4 Retail Pricing (US Market)
- **Base Unit**: ~$999 USD (includes device and basic accessories)
- **Vehicle-Specific Harness**: $50-$150 USD (varies by vehicle)
- **Additional Accessories**: $20-$100 USD (mounts, cables, etc.)
- **Total Typical Cost**: $1,070-$1,250 USD per vehicle

#### Manufacturing Cost Breakdown (Estimated)
| Component Category | Estimated Cost (USD) | Notes |
|-------------------|---------------------|-------|
| SoC & MCU | $80-$120 | Snapdragon 845 class + STM32H7 |
| Camera Modules | $60-$100 | Triple camera system with ISPs |
| Connectivity Modules | $40-$70 | LTE, Wi-Fi, GPS modules |
| CAN Interface Board | $30-$50 | Panda board with transceivers |
| Memory & Storage | $20-$40 | RAM and flash storage |
| Power Management | $15-$25 | Power ICs and regulators |
| Mechanical Parts | $30-$50 | Enclosure, fan, mounting |
| PCB & Assembly | $40-$60 | Multi-layer PCBs, SMT assembly |
| Testing & QA | $20-$40 | Quality assurance and testing |
| **Subtotal (BOM + Assembly)** | **$335-$555** | Component and assembly costs |
| Overhead & Margin | $200-$300 | R&D, overhead, profit margin |
| **Estimated Manufacturing Cost** | **$535-$855** | Before retail markup |

#### Low-Cost Shenzhen Manufacturing Option

For cost optimization, manufacturing in Shenzhen, China offers significant advantages:

**Cost Advantages**:
- **Component Sourcing**: Direct access to component suppliers (30-40% cost reduction)
- **Labor Costs**: Lower assembly and testing labor costs (50-60% reduction)
- **Scale Economics**: Volume pricing for components
- **Local Supply Chain**: Reduced shipping and import costs

**Estimated Shenzhen Manufacturing Cost**:
| Item | Estimated Cost (USD) | Notes |
|------|---------------------|-------|
| Components (local sourcing) | $250-$400 | 30-40% reduction vs US sourcing |
| PCB Manufacturing | $20-$35 | Local PCB fabrication |
| SMT Assembly | $15-$25 | Automated assembly in Shenzhen |
| Mechanical Parts | $20-$35 | Local injection molding and machining |
| Testing & QA | $15-$25 | Local testing facilities |
| **Subtotal** | **$320-$520** | Manufacturing cost in Shenzhen |
| Overhead & Margin | $100-$200 | Reduced overhead in China |
| **Estimated Total Cost** | **$420-$720** | Shenzhen-manufactured unit |

**Potential Cost Savings**: 40-50% reduction compared to US manufacturing

**Key Shenzhen Suppliers**:
- **Camera Modules**: OV/OmniVision, Sony (local distributors)
- **SoC**: Qualcomm (China distribution)
- **MCU**: STMicroelectronics (local distributors)
- **CAN Transceivers**: NXP, TI (local suppliers)
- **PCB Assembly**: Local SMT factories (Huaqiangbei area)
- **Mechanical Parts**: Local injection molding and CNC shops

**Considerations for Shenzhen Manufacturing**:
- Quality control standards must be maintained
- IP protection and security considerations
- Supply chain reliability and backup suppliers
- Regulatory compliance (CE, FCC, CCC certifications)
- Shipping and logistics to end markets

### Advantages for Light Truck Application

- **CAN FD Support**: Enables higher bandwidth for complex vehicle systems
- **Enhanced Cooling**: Robust thermal management for commercial vehicle environments
- **Robust Harness**: Industrial-grade harness system
- **Multiple CAN Buses**: Support for complex vehicle architectures
- **Compact Design**: Smaller form factor suitable for commercial vehicle installation
- **Cost-Effective**: Potential for significant cost reduction through Shenzhen manufacturing

## Vehicle-Specific Considerations

### Light Truck Characteristics

Light trucks have different characteristics compared to passenger vehicles:

- **Higher Mass**: Typically 2000-2500 kg curb weight, up to 4500 kg GVW
- **Longer Wheelbase**: 2.85m - 3.28m depending on cab configuration
- **Different Dynamics**: Higher center of gravity, different steering characteristics
- **Payload Variations**: Significant weight changes between empty and loaded conditions
- **Operating Environment**: Urban delivery routes, frequent stops, various road conditions

### Camera Positioning

- Higher vehicle height may require camera mount adjustment
- Different viewing angles compared to passenger vehicles
- May need calibration for truck-specific perspective

### Model Adaptation

**Important**: The end-to-end driving model does NOT require retraining or fine-tuning for light trucks.

**Reasoning**:
1. The model outputs high-level actions (desired curvature), not direct vehicle control commands
2. Vehicle-specific parameters (mass, wheelbase, steerRatio) are configured in the control layer
3. Road perception (lanes, vehicles, obstacles) is vehicle-agnostic
4. Vehicle-specific tuning happens in control algorithms, not the model

## OpenPilot Software Architecture for Light Truck Support

### System Architecture Overview

OpenPilot uses a modular architecture where vehicle-specific code is separated from the core driving logic. The system consists of several key components:

```
┌─────────────────────────────────────────────────────────────────┐
│                    OpenPilot Software Stack                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Modeld     │───▶│  Controlsd   │───▶│     Card     │      │
│  │ (Vision AI)  │    │  (Planning)  │    │  (CAN I/O)   │      │
│  │              │    │              │    │              │      │
│  │ End-to-End   │    │ Lateral &    │    │ CarInterface │      │
│  │ Model        │    │ Longitudinal │    │ (Aochi)      │      │
│  │              │    │ Control      │    │              │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         │                    │                  │                │
│         │                    │                  │                │
│         └────────────────────┴──────────────────┘                │
│                            │                                     │
│                    ┌───────▼────────┐                           │
│                    │     Panda      │                           │
│                    │  (Safety FW)   │                           │
│                    └───────┬────────┘                           │
└────────────────────────────┼─────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Vehicle CAN   │
                    │     Bus(es)    │
                    └─────────────────┘
```

### Data Flow: Model to Vehicle Control

The complete data flow for light truck control follows this path:

1. **Vision Input** (`modeld/modeld.py`)
   - Main camera and wide-angle camera capture images
   - Images processed at 20Hz (256×512 resolution)
   - YUV420 format with 6 channels

2. **End-to-End Model** (`selfdrive/modeld/models/`)
   - **Vision Model**: Processes images → extracts features (512-dim vector)
   - **Temporal Policy Model**: Uses feature buffer + vehicle state → outputs desired curvature
   - **Outputs**:
     - Desired curvature (steering intent)
     - Lane lines and road edges
     - Lead vehicle predictions
     - **Note**: Model outputs are vehicle-agnostic - no retraining needed for light trucks

3. **Planning & Control** (`selfdrive/controls/controlsd.py`)
   - Receives model outputs (desired curvature)
   - Applies vehicle-specific parameters (mass, wheelbase, steerRatio)
   - Calculates steering torque/angle commands
   - Manages longitudinal control (ACC)

4. **Car Interface** (`opendbc/car/aochi/interface.py`)
   - Converts openpilot commands to vehicle-specific format
   - Applies vehicle-specific limits and tuning

5. **Car Controller** (`opendbc/car/aochi/carcontroller.py`)
   - Generates CAN messages for vehicle control
   - Implements rate limiting and safety checks

6. **CAN Communication** (`selfdrive/car/card.py`)
   - Sends CAN messages via Panda interface
   - Receives vehicle state from CAN bus

7. **Safety Layer** (`panda/board/safety/`)
   - Hardware-level safety enforcement
   - Validates commands before transmission

### Where Changes Are Made for Light Truck Support

#### 1. Vehicle Registration (`opendbc/car/values.py`)

**Location**: `opendbc_repo/opendbc/car/values.py`

**Changes**:
```python
from opendbc.car.aochi.values import CAR as AOCHI
# Add AOCHI to Platform union type
Platform = AOCHI | BODY | CHRYSLER | ...
```

**Purpose**: Registers Aochi brand in the openpilot platform system.

#### 2. Vehicle Interface (`opendbc/car/aochi/interface.py`)

**Location**: `opendbc_repo/opendbc/car/aochi/interface.py`

**Key Functions**:
- `_get_params()`: Configures vehicle-specific parameters
  - Sets brand, safety model
  - Configures steering actuator delay
  - Sets vehicle dynamics parameters (mass, wheelbase, steerRatio)
  - Configures lateral tuning (torque-based control)
  - Sets speed limits and enable conditions

**Light Truck Specific Configuration**:
```python
ret.mass = 2200.0  # kg, light truck curb weight
ret.wheelbase = 2.85  # meters
ret.steerRatio = 15.0  # Light truck steering ratio
ret.centerToFront = ret.wheelbase * 0.44
ret.minEnableSpeed = 0.0  # Enable at standstill
ret.minSteerSpeed = 0.0  # Steering at all speeds
ret.transmissionType = structs.CarParams.TransmissionType.manual
```

#### 3. CAN Message Parsing (`opendbc/car/aochi/carstate.py`)

**Location**: `opendbc_repo/opendbc/car/aochi/carstate.py`

**Key Functions**:
- `update()`: Parses CAN messages → CarState structure
  - Extracts wheel speeds, steering angle, brake/gas pedal
  - Determines vehicle state (standstill, gear, cruise control)
  - Detects driver inputs (steering torque, pedal presses)

**CAN Parser Setup**:
```python
@staticmethod
def get_can_parser(CP):
    signals = [
        ("WHEEL_SPEED_FL", "WHEEL_SPEEDS", 0),
        ("STEER_ANGLE", "STEER", 0),
        # ... more signals after CAN analysis
    ]
    checks = [
        ("WHEEL_SPEEDS", 100),  # 100Hz message
        ("STEER", 100),
        # ... more checks
    ]
    return CANParser(DBC[CP.carFingerprint][Bus.pt], signals, checks, Bus.pt)
```

#### 4. Control Command Generation (`opendbc/car/aochi/carcontroller.py`)

**Location**: `opendbc_repo/opendbc/car/aochi/carcontroller.py`

**Key Functions**:
- `update()`: Converts CarControl → CAN messages
  - Calculates steering torque from desired curvature
  - Applies driver torque limits
  - Generates cruise control button commands
  - Creates CAN messages for transmission

**Steering Control Flow**:
```python
# 1. Receive desired torque from controlsd
new_torque = int(round(CC.actuators.torque * CarControllerParams.STEER_MAX))

# 2. Apply driver torque limits (safety)
apply_torque = apply_driver_steer_torque_limits(
    new_torque, self.apply_torque_last, CS.out.steeringTorque, CarControllerParams
)

# 3. Pack into CAN message
can_sends.append(aochican.create_steering_control(
    self.packer, self.CP, self.frame, apply_torque, cam_lkas
))
```

#### 5. CAN Message Definitions (`opendbc/car/aochi/aochican.py`)

**Location**: `opendbc_repo/opendbc/car/aochi/aochican.py`

**Key Functions**:
- `create_steering_control()`: Packs steering command into CAN message
- `create_button_cmd()`: Creates cruise control button messages
- `create_alert_command()`: Generates HUD alert messages

#### 6. Vehicle Parameters (`opendbc/car/aochi/values.py`)

**Location**: `opendbc_repo/opendbc/car/aochi/values.py`

**Key Components**:
- `AochiCarSpecs`: Vehicle physical parameters
- `CarControllerParams`: Control limits and tuning
- `CAR`: Platform configurations for different variants

**Light Truck Parameters**:
```python
class AochiCarSpecs(CarSpecs):
    mass: float = 2200.0  # kg
    wheelbase: float = 2.85  # meters
    steerRatio: float = 15.0
    centerToFrontRatio: float = 0.44
    tireStiffnessFactor: float = 1.0

class CarControllerParams:
    STEER_MAX = 1000  # Maximum steering torque
    STEER_DELTA_UP = 10  # Torque increase rate
    STEER_DELTA_DOWN = 25  # Torque decrease rate
    ACCEL_MAX = 1.5  # m/s^2
    ACCEL_MIN = -3.5  # m/s^2
```

#### 7. DBC File (`opendbc/can/dbc_files/aochi_a1.dbc`)

**Location**: `opendbc_repo/opendbc/can/dbc_files/aochi_a1.dbc`

**Purpose**: Defines CAN message structure (message IDs, signal definitions, scaling)

**Example**:
```dbc
BO_ 200 STEER_CMD: 8 ECU_NAME
 SG_ STEER_TORQUE_CMD : 0|16@1- (1,0) [-2048|2047] "" ECU_NAME
 SG_ STEER_REQUEST : 16|1@1+ (1,0) [0|1] "" ECU_NAME
 SG_ COUNTER : 18|2@1+ (1,0) [0|3] "" ECU_NAME
 SG_ CHECKSUM : 56|8@1+ (1,0) [0|255] "" ECU_NAME
```

#### 8. Safety Code (`opendbc/safety/modes/aochi.h`)

**Location**: `opendbc_repo/opendbc/safety/modes/aochi.h` (to be created)

**Purpose**: Hardware-level safety validation in Panda firmware

**Key Functions**:
- `aochi_rx_hook()`: Validates incoming CAN messages
- `aochi_tx_hook()`: Validates outgoing control commands
- `aochi_init()`: Configures allowed messages and limits

### Model Integration Details

#### Why No Model Retraining is Needed

The end-to-end model architecture separates perception from control:

1. **Model Outputs** (vehicle-agnostic):
   - Desired curvature (high-level steering intent)
   - Lane line predictions
   - Road edge detection
   - Lead vehicle tracking
   - These outputs are universal across vehicle types

2. **Control Layer** (vehicle-specific):
   - Converts desired curvature → steering torque/angle
   - Uses vehicle parameters (mass, wheelbase, steerRatio)
   - Applies vehicle-specific limits and tuning
   - All light truck adaptation happens here

#### Model Input Processing

**Vision Inputs** (`selfdrive/modeld/modeld.py`):
```python
# Two consecutive frames at 20Hz
imgs_cl = {
    'input_imgs': self.frames['input_imgs'].prepare(buf, transform),
    'big_input_imgs': self.frames['big_input_imgs'].prepare(wbuf, transform_wide)
}
```

**Policy Inputs**:
- Feature buffer: 5 seconds temporal context (100 frames × 512 dims)
- Desire states: Lane change, turn intentions
- Traffic convention: Left/right-hand drive
- Lateral control params: Speed, steering delay
- Previous desired curvatures: Historical steering commands

#### Model Output Processing

**Vision Model Output**:
- Hidden state features (512-dim vector)
- Lane lines and road edges
- Lead vehicle predictions

**Policy Model Output**:
- Desired curvature (steering intent)
- Action completion status

**Conversion to Vehicle Control** (`selfdrive/controls/controlsd.py`):
```python
# Model outputs desired curvature
desired_curvature = model_output['desired_curvature']

# Vehicle model converts to steering angle
steering_angle = VehicleModel(CP).calc_steering_angle(desired_curvature, v_ego)

# Lateral control converts to torque
steering_torque = LatControlTorque(CP).update(steering_angle, v_ego, ...)

# CarController converts to CAN message
can_message = CarController.create_steering_control(steering_torque)
```

### Vehicle-Specific Parameter Flow

```
Model Output (Desired Curvature)
    ↓
Vehicle Model (uses CP.mass, CP.wheelbase, CP.steerRatio)
    ↓
Lateral Control (uses CP.lateralTuning, CP.steerActuatorDelay)
    ↓
CarController (uses CarControllerParams.STEER_MAX, limits)
    ↓
CAN Message (vehicle-specific protocol)
    ↓
Panda Safety (validates against safety limits)
    ↓
Vehicle CAN Bus
```

### Implementation Checklist

To add light truck support, implement these components:

- [x] **1. Vehicle Registration**
  - [x] Add AOCHI to `opendbc/car/values.py`
  - [x] Create `opendbc/car/aochi/` directory structure

- [x] **2. Vehicle Interface**
  - [x] Implement `interface.py` with `_get_params()`
  - [x] Configure vehicle parameters (mass, wheelbase, steerRatio)
  - [x] Set up safety model configuration

- [x] **3. CAN Parsing**
  - [x] Create `carstate.py` with `update()` method
  - [x] Implement `get_can_parser()` with signal definitions
  - [ ] Update with actual CAN message IDs (after CAN analysis)

- [x] **4. Control Commands**
  - [x] Create `carcontroller.py` with `update()` method
  - [x] Implement steering control command generation
  - [ ] Update with actual CAN message packing (after CAN analysis)

- [x] **5. CAN Helpers**
  - [x] Create `aochican.py` with message packing functions
  - [ ] Implement actual message packing (after CAN analysis)

- [x] **6. Vehicle Parameters**
  - [x] Define `AochiCarSpecs` in `values.py`
  - [x] Configure `CarControllerParams` with limits
  - [ ] Tune parameters based on vehicle testing

- [x] **7. DBC File**
  - [x] Create `aochi_a1.dbc` with placeholder definitions
  - [ ] Update with actual CAN message definitions (after CAN analysis)

- [ ] **8. Safety Code**
  - [ ] Create `safety_aochi.h` in `opendbc/safety/modes/`
  - [ ] Implement RX/TX hooks
  - [ ] Configure safety limits
  - [ ] Add to `safety.h` includes

- [ ] **9. Fingerprinting**
  - [ ] Add CAN fingerprints to `fingerprints.py`
  - [ ] Test fingerprinting on actual vehicle

- [ ] **10. Testing**
  - [ ] Unit tests for CAN parsing
  - [ ] Unit tests for control commands
  - [ ] Safety code tests
  - [ ] Vehicle integration tests

### Code Locations Summary

| Component | Location | Status |
|-----------|----------|--------|
| Vehicle Registration | `opendbc/car/values.py` | ✅ Complete |
| Car Interface | `opendbc/car/aochi/interface.py` | ✅ Complete |
| CAN Parsing | `opendbc/car/aochi/carstate.py` | ✅ Structure complete, needs CAN IDs |
| Control Commands | `opendbc/car/aochi/carcontroller.py` | ✅ Structure complete, needs CAN IDs |
| CAN Helpers | `opendbc/car/aochi/aochican.py` | ✅ Structure complete, needs CAN IDs |
| Vehicle Parameters | `opendbc/car/aochi/values.py` | ✅ Complete |
| DBC File | `opendbc/can/dbc_files/aochi_a1.dbc` | ✅ Template complete, needs CAN IDs |
| Safety Code | `opendbc/safety/modes/aochi.h` | ⏳ Pending CAN analysis |
| Fingerprints | `opendbc/car/aochi/fingerprints.py` | ✅ Structure complete, needs data |

## Implementation Details

### Vehicle Parameters

Key parameters configured for light trucks:

- **Mass**: 2200-2500 kg (curb weight)
- **Wheelbase**: 2.85m / 3.28m (single/extended cab)
- **Steer Ratio**: ~15.0 (to be determined through testing)
- **Center to Front Ratio**: ~0.44
- **Tire Stiffness Factor**: 1.0 (may need tuning)
- **Min Enable Speed**: 0.0 m/s (if stop-and-go capable)
- **Min Steer Speed**: 0.0 m/s

### Control System Design

**Steering Control**:
- Torque-based or angle-based (to be determined)
- Steering limits configured for light truck dynamics
- Driver override detection

**Longitudinal Control**:
- ACC override (if stock ACC available)
- Direct throttle/brake control
- Stock ACC integration
- Acceleration/deceleration limits for commercial vehicles

**Safety Limits**:
- Maximum steering torque/rate
- Maximum acceleration/deceleration
- Speed limits
- Fault condition handling

## Testing Procedures

### Development Testing

1. **Static Analysis**: Code linting, type checking, interface validation
2. **Unit Testing**: CAN message parsing, control command generation, safety validation
3. **Simulation Testing**: CAN log replay, route-based testing, scenario testing

### Vehicle Testing

1. **Basic Functionality**: CAN communication, message parsing, control commands
2. **Safety Validation**: Steering limits, driver override, fault handling
3. **Performance Testing**: Steering response, acceleration/braking, system latency
4. **Endurance Testing**: Extended sessions, various conditions, different payloads

### Test Scenarios

- Highway driving (60-80 km/h)
- Urban driving (30-50 km/h)
- Stop-and-go traffic
- Lane changes
- Curves and turns
- Various road surfaces
- Different payload conditions (empty, loaded)

## Future Expansion Plans

### Additional Wuzheng Models

The same approach can be applied to:
- Additional 奥驰 series vehicles
- Different cab configurations
- Variants with different engines/transmissions

### Trash Cleanup Truck Support

Planned for future expansion:
- Likely shares base platform with A1
- Additional body control systems
- Different operating patterns (frequent stops)
- Enhanced safety for urban operation

## Related Documentation

- [Technical Port Design Document](technical-port-design-aochi.md)
- [Business Plan](business-plan-aochi-port.md)
- [OpenPilot Car Porting Guide](car-porting/what-is-a-car-port.md)

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-XX | Initial | Initial document creation with basic hardware requirements and implementation details |
| 1.1 | 2025-01-XX | Update | Added detailed Comma 4 hardware specifications, component breakdown, and cost analysis |
| 1.2 | 2025-01-XX | Update | Added Shenzhen manufacturing option and low-cost alternatives |
| 1.3 | 2025-01-XX | Update | Added detailed OpenPilot software architecture and implementation design section |

## Status

**Current Status**: Implementation in progress

**Last Updated**: 2025-01-XX

**Next Steps**:
1. CAN bus analysis
2. Vehicle parameter determination
3. Control system implementation
4. Safety code development
5. Testing and validation
6. Cost optimization through Shenzhen manufacturing evaluation

