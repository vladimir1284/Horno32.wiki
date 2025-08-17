# HeatingController Class Documentation

## Overview

The `HeatingController` class provides intelligent PWM-based power control for heating elements with built-in I²t (current-squared-time) protection and temperature compensation. Designed for ESP32 microcontrollers, it ensures safe operation of resistive heating elements by preventing thermal overload while maximizing performance.

## Key Features

- **PWM Power Control**: 10-bit resolution PWM output with configurable power levels (0-100%)
- **I²t Protection**: Sliding window thermal protection prevents resistor damage from overcurrent
- **Temperature Compensation**: Automatic power derating based on ambient/oven temperature
- **Multi-Instance Support**: Automatic channel/timer allocation for multiple heating elements
- **Real-time Monitoring**: Continuous status reporting and protection monitoring

## Architecture

### Protection Algorithm

The controller implements a sophisticated I²t protection scheme that monitors the thermal energy applied to the heating element over a sliding time window. This prevents damage from both instantaneous overcurrent and accumulated thermal stress.

**I²t Calculation**: `I²t ∝ (power%)² × time_interval`

The algorithm maintains a circular buffer of power samples and calculates the cumulative thermal energy. When approaching safety limits, it automatically reduces power output to stay within safe operating parameters.

### PWM Configuration

- **Frequency**: 0.1 Hz (10-second period) for optimal thermal response
- **Resolution**: 10-bit (1024 discrete power levels)
- **Channel Management**: Automatic allocation of LEDC channels and timers

## Configuration Parameters

### Core PWM Settings
```cpp
#define PWM_PERIOD_MS           10000    // 10 seconds period
#define PWM_FREQUENCY           1        // 0.1 Hz
#define PWM_RESOLUTION          10       // 10-bit resolution (0-1023)
```

### I²t Protection
```cpp
#define I2T_WINDOW_SIZE         120      // 120-second sliding window
#define I2T_SAMPLE_INTERVAL     1000     // 1-second sampling
#define MAX_I2T_VALUE           3600.0   // Maximum thermal energy limit
#define POWER_REDUCTION_FACTOR  0.95     // Safety margin when limiting
```

### Temperature Compensation
```cpp
#define TEMP_SAFETY_THRESHOLD   80.0     // °C threshold for derating
#define TEMP_DERATING_FACTOR    0.8      // 20% power reduction above threshold
```

## API Reference

### Constructor
```cpp
HeatingController(int pin)
```
Creates a new heating controller instance for the specified GPIO pin. Automatically assigns unique PWM channel and timer.

### Initialization
```cpp
bool begin()
```
Initializes the LEDC PWM subsystem. Must be called before using the controller.

**Returns**: `true` if initialization successful, `false` on error

### Power Control
```cpp
void setDesiredPower(float power_percent)
```
Sets the target power output (0-100%). Actual output may be limited by protection algorithms.

```cpp
void update()
```
**Critical**: Must be called regularly in the main loop (at least every second) to update I²t calculations and apply protection algorithms.

### Temperature Input
```cpp
void setOvenTemperature(float temperature_celsius)
```
Updates the current oven/ambient temperature for thermal compensation calculations.

### Status Methods

#### Power Status
```cpp
float getDesiredPower() const     // User-requested power level
float getActualPower() const      // Current output power level
float getLimitedPower() const     // Power after applying all limitations
```

#### Protection Status
```cpp
float getCurrentI2t() const       // Current I²t accumulation
float getMaxI2t() const          // Maximum allowed I²t (with temp compensation)
bool isI2tLimiting() const       // True if I²t protection is active
float getI2tUtilization() const  // I²t usage as fraction (0.0-1.0)
```

#### Temperature Status
```cpp
bool isTemperatureValid() const   // True if temperature data available
float getOvenTemperature() const  // Current temperature reading
```

## Usage Example

```cpp
#include "HeatingController.h"

// Create controller instance
HeatingController heater(GPIO_NUM_25);

void setup() {
    Serial.begin(115200);
    
    // Initialize the heating controller
    if (!heater.begin()) {
        Serial.println("Failed to initialize heating controller!");
        return;
    }
    
    // Set initial power level
    heater.setDesiredPower(75.0); // 75% power
}

void loop() {
    // Update temperature reading (from your temperature sensor)
    float current_temp = readTemperatureSensor();
    heater.setOvenTemperature(current_temp);
    
    // CRITICAL: Call update() regularly
    heater.update();
    
    // Monitor status
    if (heater.isI2tLimiting()) {
        Serial.printf("I²t protection active - power limited to %.1f%%\n", 
                     heater.getActualPower());
    }
    
    // Log utilization
    Serial.printf("I²t utilization: %.1f%%\n", 
                 heater.getI2tUtilization() * 100.0);
    
    delay(1000);
}
```

## Multi-Instance Usage

The class supports multiple heating elements with automatic resource management:

```cpp
HeatingController heater1(GPIO_NUM_25);  // Gets channel 0, timer 0
HeatingController heater2(GPIO_NUM_26);  // Gets channel 1, timer 0
HeatingController heater3(GPIO_NUM_27);  // Gets channel 2, timer 0
// ... up to 8 instances with automatic channel allocation
```

## Safety Features

### I²t Protection Behavior

1. **Normal Operation** (I²t < 80% of limit): Full power available
2. **Approaching Limit** (I²t 80-90% of limit): Gradual power reduction
3. **At Limit** (I²t > 90% of limit): Aggressive power limiting with 5% safety margin
4. **Overload** (I²t ≥ 100% of limit): Complete power cutoff until thermal energy dissipates

### Temperature Compensation

- **Below 80°C**: Normal operation
- **Above 80°C**: 20% reduction in maximum I²t limit to account for elevated ambient temperature

### Error Handling

The controller gracefully handles:
- PWM initialization failures
- Invalid power settings (automatically clamped)
- Missing temperature data (assumes safe operation)
- Timer/channel conflicts (automatic allocation)

## Performance Characteristics

- **Response Time**: 1-second update cycle
- **Thermal Window**: 120-second sliding window for I²t calculations
- **Power Resolution**: 1% increments (100 discrete levels)
- **Memory Usage**: ~480 bytes per instance (primarily for I²t sample buffer)

## Tuning Guidelines

### Adjusting I²t Limits

The `MAX_I2T_VALUE` should be set based on your heating element specifications:

```cpp
// For high-power resistors (>100W)
#define MAX_I2T_VALUE           7200.0   

// For medium-power resistors (50-100W)  
#define MAX_I2T_VALUE           3600.0   // Default

// For low-power resistors (<50W)
#define MAX_I2T_VALUE           1800.0   
```

### PWM Frequency Considerations

The default 0.1 Hz (10-second period) is optimized for thermal systems. Consider adjusting for different applications:

- **Faster thermal response needed**: Increase to 0.2-0.5 Hz
- **Very slow thermal systems**: Decrease to 0.05 Hz
- **EMI concerns**: Consider higher frequencies (1-10 Hz) with appropriate filtering

## Troubleshooting

### Common Issues

**Controller not responding to power changes**
- Ensure `update()` is called regularly in main loop
- Check that `begin()` returned `true`
- Verify GPIO pin is not already in use

**Power output lower than expected**
- Check I²t utilization with `getI2tUtilization()`
- Verify temperature compensation isn't active
- Monitor logs for protection activation messages

**PWM initialization failures**
- Ensure sufficient PWM channels available (max 8 instances)
- Check for conflicts with other LEDC usage in your project
- Verify ESP32 variant supports required LEDC features

### Debug Logging

Enable different log levels for troubleshooting:

```cpp
// In your main code
esp_log_level_set("HeatingController", ESP_LOG_DEBUG);  // Detailed operation info
esp_log_level_set("HeatingController", ESP_LOG_VERBOSE); // I²t calculations
```

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Current | Initial implementation with I²t protection and temperature compensation |

## Dependencies

- **ESP-IDF**: LEDC driver for PWM generation
- **Arduino Framework**: Core Arduino functions (`millis()`, `constrain()`, etc.)

## License

[Add your project license information here]

---

*For technical support or feature requests, contact [your team/email]*