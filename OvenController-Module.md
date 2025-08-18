## Overview

The OvenController module is a comprehensive ESP32-based control system designed for dual-resistor ovens using PlatformIO. It provides intelligent heating control with both manual and automatic modes, featuring advanced temperature prediction and proportional power distribution between top and bottom heating elements.

## Features

- **Dual Control Modes**: Manual and Automatic operation
- **Smart Heating Logic**: Adaptive control strategy based on temperature differential
- **PID Control**: Precision temperature control near setpoint
- **Temperature Prediction**: Prevents overshoot using predictive algorithms
- **Proportional Power Distribution**: Configurable bias between heating elements
- **ESP32 Compatible**: Optimized for ESP32 microcontrollers with PlatformIO

## Dependencies

### Required Libraries

1. **Arduino PID Library**: [https://github.com/br3ttb/Arduino-PID-Library](https://github.com/br3ttb/Arduino-PID-Library)
   - Provides the core PID control functionality
   - Install via PlatformIO Library Manager: `lib_deps = br3ttb/PID@^1.2.1`

2. **OvenTemperaturePredictor**: Custom temperature prediction library (must be included in project)

## Installation

### PlatformIO Setup

Add to your `platformio.ini` file:

```ini
[env:esp32]
platform = espressif32
board = esp32dev
framework = arduino
lib_deps = 
    br3ttb/PID@^1.2.1
```

### Project Structure

```
project/
├── src/
│   ├── main.cpp
│   ├── OvenController.h
│   ├── OvenController.cpp
│   └── OvenTemperaturePredictor.h
├── platformio.ini
└── README.md
```

## API Reference

### Constructor and Initialization

#### `OvenController()`
Creates a new OvenController instance with default parameters.

#### `void begin()`
Initializes the controller. Must be called in `setup()` before using the controller.

```cpp
OvenController oven;

void setup() {
    oven.begin();
}
```

### Core Functions

#### `ResistorOutputs computeOutputs(double currentTemp)`
**Main computation function** - Call this periodically from your main loop.

- **Parameters**: `currentTemp` - Current oven temperature in °C
- **Returns**: `ResistorOutputs` struct with `topResistor` and `bottomResistor` values (0-100)
- **Frequency**: Call every 1-2 seconds for optimal performance

```cpp
void loop() {
    float temp = readTemperatureSensor();
    ResistorOutputs outputs = oven.computeOutputs(temp);
    
    setTopHeater(outputs.topResistor);
    setBottomHeater(outputs.bottomResistor);
    
    delay(1000);
}
```

### Mode Control

#### `void setMode(ControlMode mode)`
Sets the control mode.

- **MANUAL_MODE**: Direct control of heating elements
- **AUTOMATIC_MODE**: Intelligent temperature control

#### `ControlMode getMode()`
Returns the current control mode.

### Temperature Control

#### `void setSetpoint(double temp)`
Sets target temperature for automatic mode.

```cpp
oven.setSetpoint(220.0); // Set target to 220°C
```

#### `double getSetpoint()`
Returns current setpoint temperature.

### Manual Mode Control

#### `void setManualOutputs(double topValue, double bottomValue)`
Sets manual output values for both resistors (0-100).

```cpp
oven.setMode(MANUAL_MODE);
oven.setManualOutputs(75.0, 85.0); // Top: 75%, Bottom: 85%
```

### Power Distribution

#### `void setResistorProportion(double proportion)`
**Key Feature**: Controls power distribution between heating elements.

- **Range**: -1.0 to 1.0
- **-1.0**: Maximum bias toward bottom resistor
- **0.0**: Equal power distribution (default)
- **1.0**: Maximum bias toward top resistor

**Examples**:
```cpp
// Equal distribution
oven.setResistorProportion(0.0);   // 80% output → Top: 80%, Bottom: 80%

// 10% bias toward top
oven.setResistorProportion(0.1);   // 80% output → Top: 85%, Bottom: 75%

// 20% bias toward bottom  
oven.setResistorProportion(-0.2);  // 80% output → Top: 70%, Bottom: 90%
```

#### `double getResistorProportion()`
Returns current proportion setting.

### PID Configuration

#### `void setPIDParameters(double kp, double ki, double kd)`
Configures PID controller parameters.

```cpp
oven.setPIDParameters(2.5, 1.2, 0.8);
```

Default values (defined in header):
- `DEFAULT_KP = 2.0`
- `DEFAULT_KI = 5.0` 
- `DEFAULT_KD = 1.0`

### Status Methods

#### `AutoState getAutoState()`
Returns current automatic control state:
- `FULL_POWER`: Heating at maximum power
- `PID_CONTROL`: Using PID for precision control
- `COOLING_WAIT`: Waiting period after prediction-based shutdown
- `TEMPERATURE_PREDICTION`: Using predictor with full power

#### `double getCurrentTemperature()`
Returns last temperature reading.

#### `void resetTemperaturePredictor()`
Clears temperature prediction history.

## Control Logic

### Automatic Mode Algorithm

The controller uses a sophisticated multi-stage approach:

1. **Full Power Stage** (`tempDifference > 20°C`)
   - Applies 100% power to both resistors
   - Continuously monitors temperature rise
   - Uses prediction algorithm to prevent overshoot

2. **Temperature Prediction**
   - Analyzes heating curve to predict setpoint arrival
   - If setpoint will be reached within 5 minutes → triggers cooling phase
   - Shuts off heating elements for 1 minute to prevent overshoot

3. **PID Control Stage** (`tempDifference ≤ 20°C`)
   - Precision control using PID algorithm
   - Activated when close to or above setpoint
   - Maintains stable temperature

4. **Cooling Wait**
   - 1-minute period with heaters off
   - Prevents temperature overshoot
   - Automatically transitions to PID control

### Flow Diagram
```mermaid
flowchart TD
    A[computeOutputs called with currentTemp] --> B[Update currentTemperature and pidInput]
    B --> C[Add temperature reading to predictor]
    C --> D{Control Mode?}
    
    %% Manual Mode Branch
    D -->|MANUAL_MODE| E[Return manual values]
    E --> Z[Apply proportional distribution and return outputs]
    
    %% Automatic Mode Branch
    D -->|AUTOMATIC_MODE| F[Calculate tempDifference = currentTemp - setpoint]
    F --> G{Currently in cooling wait?}
    
    %% Cooling Wait Check
    G -->|Yes| H{Wait time > 60 seconds?}
    H -->|No| I[Return outputs = 0, 0]
    H -->|Yes| J[End cooling wait<br/>Set state = PID_CONTROL]
    J --> K[Update auto state based on tempDifference]
    
    %% State Update Logic
    G -->|No| K[Update auto state based on tempDifference]
    K --> L{tempDifference >= 0?}
    L -->|Yes| M[Set state = PID_CONTROL]
    L -->|No| N{tempDifference >= -20°C?}
    N -->|Yes| O[Set state = PID_CONTROL]
    N -->|No| P[Set state = TEMPERATURE_PREDICTION]
    
    %% State Processing
    M --> Q{Current Auto State?}
    O --> Q
    P --> Q
    
    %% Full Power State
    Q -->|FULL_POWER| R[Apply 100% power to both resistors]
    R --> S[Calculate proportional distribution]
    S --> Z
    
    %% PID Control State
    Q -->|PID_CONTROL| T[Run PID computation]
    T --> U[Use PID output for both resistors]
    U --> V[Calculate proportional distribution]
    V --> Z
    
    %% Cooling Wait State
    Q -->|COOLING_WAIT| W[Return outputs = 0, 0]
    W --> Z
    
    %% Temperature Prediction State
    Q -->|TEMPERATURE_PREDICTION| X{Predictor has enough data?}
    X -->|No| Y[Continue with 100% power]
    Y --> AA[Calculate proportional distribution]
    AA --> Z
    
    X -->|Yes| BB[Get prediction result]
    BB --> CC{Will reach setpoint in < 5 minutes?}
    CC -->|No| DD[Continue with 100% power]
    DD --> EE[Calculate proportional distribution]
    EE --> Z
    
    CC -->|Yes| FF[Start cooling wait period]
    FF --> GG[Set coolingStartTime = now]
    GG --> HH[Set isCoolingWaitActive = true]
    HH --> II[Set state = COOLING_WAIT]
    II --> JJ[Return outputs = 0, 0]
    JJ --> Z
    
    %% Final Output Calculation
    Z --> KK[Apply resistor proportion bias]
    KK --> LL{Proportion > 0?}
    LL -->|Yes| MM[Bias toward top resistor]
    LL -->|No| NN[Bias toward bottom resistor]
    LL -->|Zero| OO[Equal distribution]
    
    MM --> PP[Constrain outputs to 0-100 range]
    NN --> PP
    OO --> PP
    PP --> QQ[Return ResistorOutputs struct]
    
    %% Styling
    classDef startEnd fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    classDef process fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef output fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef state fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    
    class A,QQ startEnd
    class D,G,H,L,N,Q,X,CC,LL decision
    class B,C,F,K,T,U,V,BB,FF,GG,HH,II,KK,PP process
    class E,I,R,S,W,Y,AA,DD,EE,JJ,MM,NN,OO output
    class J,M,O,P state
```

## Configuration Parameters

### Compile-Time Constants

```cpp
#define DEFAULT_KP 2.0                    // PID Proportional gain
#define DEFAULT_KI 5.0                    // PID Integral gain  
#define DEFAULT_KD 1.0                    // PID Derivative gain
#define TEMP_THRESHOLD_FOR_PID 20.0       // PID activation threshold (°C)
#define PREDICTION_TIME_MINUTES 5         // Prediction window (minutes)
#define COOLING_WAIT_TIME_MS 60000        // Cooling wait period (ms)
#define MAX_OUTPUT 100.0                  // Maximum output percentage
#define DEFAULT_SETPOINT 200.0            // Default target temperature
#define DEFAULT_PROPORTION 0.0            // Default power distribution
```

## Complete Usage Example

```cpp
#include "OvenController.h"

OvenController oven;

void setup() {
    Serial.begin(115200);
    
    // Initialize controller
    oven.begin();
    
    // Configure for automatic mode
    oven.setMode(AUTOMATIC_MODE);
    oven.setSetpoint(220.0);                // Target: 220°C
    oven.setResistorProportion(0.1);        // 10% bias to top
    oven.setPIDParameters(2.5, 1.2, 0.8);  // Custom PID tuning
    
    Serial.println("Oven Controller Started");
}

void loop() {
    // Read temperature from your sensor
    float currentTemp = readTemperatureSensor();
    
    // Compute control outputs
    ResistorOutputs outputs = oven.computeOutputs(currentTemp);
    
    // Apply to hardware
    setTopHeaterPWM(outputs.topResistor);
    setBottomHeaterPWM(outputs.bottomResistor);
    
    // Debug output
    Serial.printf("Temp: %.1f°C, Top: %.1f%%, Bottom: %.1f%%, State: %d\n",
                  currentTemp, outputs.topResistor, outputs.bottomResistor, 
                  oven.getAutoState());
    
    delay(1000);
}

// Example hardware interface functions
float readTemperatureSensor() {
    // Implement your temperature sensor reading
    // e.g., thermocouple, RTD, thermistor
    return 25.0; // Placeholder
}

void setTopHeaterPWM(double percentage) {
    // Convert 0-100 percentage to PWM value
    int pwmValue = map(percentage, 0, 100, 0, 255);
    analogWrite(TOP_HEATER_PIN, pwmValue);
}

void setBottomHeaterPWM(double percentage) {
    // Convert 0-100 percentage to PWM value  
    int pwmValue = map(percentage, 0, 100, 0, 255);
    analogWrite(BOTTOM_HEATER_PIN, pwmValue);
}
```

## Advanced Features

### Temperature Prediction
The module includes sophisticated temperature prediction capabilities:
- Analyzes heating curves using exponential models
- Predicts setpoint arrival time with high accuracy
- Prevents overshoot in high-thermal-mass systems

### State Machine
Implements a robust state machine for automatic mode:
- Clean transitions between control strategies
- Timing-based state management
- Fail-safe behaviors

### Memory Management
- Efficient memory usage with configurable history buffers
- No dynamic allocation during operation
- Suitable for resource-constrained environments

## Troubleshooting

### Common Issues

1. **Temperature Oscillation**
   - Check PID parameters - reduce Kp gain
   - Verify sensor noise levels
   - Ensure adequate sampling rate

2. **Slow Response**
   - Increase PID Kp gain
   - Check temperature prediction settings
   - Verify heater power ratings

3. **Overshoot**
   - Reduce prediction time window
   - Increase cooling wait time
   - Check thermal coupling

### Debug Information

Use status methods for debugging:
```cpp
Serial.printf("Mode: %s, State: %d, Temp: %.1f, Setpoint: %.1f\n",
              oven.getMode() == AUTOMATIC_MODE ? "AUTO" : "MANUAL",
              oven.getAutoState(),
              oven.getCurrentTemperature(),
              oven.getSetpoint());
```
---