# Home Automation

A collection of Home Assistant automation scripts and templates for intelligent home energy management and automation workflows.

## Overview

This repository contains automation configurations designed to optimize home energy usage, particularly focusing on Tesla Powerwall management and solar energy optimization. The automations are built for Home Assistant and leverage various sensors and integrations to make intelligent decisions about energy consumption and storage.

## Features

### Intelligent Powerwall Management
- **Weather-based optimization**: Adjusts Powerwall settings based on weather forecasts
- **Time-of-use optimization**: Leverages utility rate structures for cost savings
- **Seasonal awareness**: Different behaviors for winter vs. summer months
- **Workday/holiday detection**: Adapts to different usage patterns

### Automation Categories

#### Energy Management
- Powerwall operation mode switching (Self-Powered vs. Time-Based Control)
- Backup reserve level adjustments based on conditions
- Super off-peak hour optimization
- Solar production forecasting integration

## Automations

### [`home-assistant/automations/powerwall-super-off-peak.yaml`](home-assistant/automations/powerwall-super-off-peak.yaml)
**Intelligent Powerwall Management for Super Off-Peak**

Optimizes Powerwall settings during super off-peak electricity hours by:
- **Triggers**: Runs at 12:05 AM and 10:00 AM daily
- **Weather Integration**: Uses Pirate Weather forecasts to predict solar generation
- **Charge Level Monitoring**: Considers current battery charge percentage
- **Seasonal Logic**: Different behavior for winter months (Nov-May)
- **Workday Detection**: Adjusts for weekends and holidays

**Decision Logic**:
- If battery > 25% AND sunny forecast → Stay in Self-Powered mode with 0% backup
- If battery < 25% OR cloudy forecast → Switch to Time-Based Control with 100% backup

### [`home-assistant/automations/powerwall-self-powered.yaml`](home-assistant/automations/powerwall-self-powered.yaml)
**Powerwall: Reset to Self-Powered after Super Off-Peak**

Resets Powerwall to normal operation after super off-peak periods:
- **Triggers**: 6:00 AM daily and 2:00 PM (winter weekdays only)
- **Purpose**: Maximizes solar energy usage during peak production hours
- **Default Settings**: Returns to Self-Powered mode with 0% backup reserve

## Prerequisites

### Home Assistant Integrations
- **Tesla Powerwall Integration**: For Powerwall control and monitoring
- **Pirate Weather**: For accurate weather forecasting
- **Workday Sensor**: For holiday and workday detection
- **Mobile App Notifications**: For automation status updates

### Required Entities
- `sensor.powerwall_charge`: Battery charge percentage
- `select.powerwall_operation_mode`: Operation mode control
- `number.powerwall_backup_reserve`: Backup reserve percentage
- `binary_sensor.workday_sensor`: Workday detection
- `sensor.pirate_weather_daily_forecast`: Weather forecast data

## Installation

1. Copy the automation files from `home-assistant/automations/` to your Home Assistant `config/automations/` directory
2. Ensure all required integrations are installed and configured
3. Update entity names to match your Home Assistant configuration
4. Restart Home Assistant or reload automations

## Configuration

### Customization Options

**Time Schedules**: Modify trigger times to match your utility's rate schedule:
```yaml
trigger:
  - platform: time
    at: "00:05:00"  # Adjust for your super off-peak start time
```

**Backup Reserve Levels**: Adjust backup percentages for your needs:
```yaml
data:
  value: 0  # Change to your preferred backup percentage
```

**Weather Conditions**: Modify weather condition lists:
```yaml
{{ tomorrow_condition in ['clear', 'sunny'] }}  # Add/remove conditions as needed
```

**Seasonal Months**: Adjust winter month detection:
```yaml
{{ now().month in [11, 12, 1, 2, 3, 4, 5] }}  # Modify for your climate
```

### Notification Setup
Update the mobile app notification target:
```yaml
service: notify.mobile_app_your_phone_name  # Replace with your device name
```

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements. When contributing:

1. Test automations thoroughly before submitting
2. Document any new dependencies or entity requirements
3. Follow Home Assistant automation best practices
4. Include example configurations for new features

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

These automations control electrical systems and energy storage devices. Use at your own risk and ensure you understand the implications of automated changes to your energy systems. Always test automations in a safe environment before deploying to production.