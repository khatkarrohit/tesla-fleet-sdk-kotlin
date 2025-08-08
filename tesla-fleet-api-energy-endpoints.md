# Tesla Fleet API - Energy Endpoints Documentation

## Overview
This document provides detailed information about the Energy endpoints in the Tesla Fleet API. These endpoints allow you to interact with Tesla energy products such as Powerwall and Solar installations.

Official documentation: https://developer.tesla.com/docs/fleet-api#energy-endpoints

## Base URL
The base URL for the Tesla Fleet API depends on the region:
- North America and Asia Pacific: `https://fleet-api.prd.na.vn.cloud.tesla.com`
- Europe, Middle East, and Africa: `https://fleet-api.prd.eu.vn.cloud.tesla.com`

## Authentication
All endpoints require OAuth 2.0 authentication with a Bearer token. See the [Authentication documentation](https://developer.tesla.com/docs/fleet-api#authentication) for details.

## Endpoints

### Get Site Info
Retrieves information about an energy site.

**Endpoint:** `GET /api/1/energy_sites/{energy_site_id}/site_info`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Response:**
```json
{
  "response": {
    "id": "string",
    "site_name": "string",
    "backup_reserve_percent": 0,
    "default_real_mode": "string",
    "installation_date": "string",
    "user_settings": {
      "storm_mode_enabled": false
    },
    "components": {
      "solar": false,
      "solar_type": "string",
      "battery": false,
      "grid": false,
      "backup": false,
      "load_meter": false,
      "storm_mode_capable": false,
      "off_grid_vehicle_charging_reserve_supported": false,
      "solar_value_enabled": false,
      "set_islanding_mode_enabled": false,
      "battery_type": "string",
      "configurable": false
    },
    "version": "string",
    "battery_count": 0,
    "nameplate_power": 0,
    "nameplate_energy": 0,
    "installation_time_zone": "string",
    "max_site_meter_power_ac": 0,
    "min_site_meter_power_ac": 0.0
  }
}
```

### Get Live Status
Retrieves the current status of an energy site.

**Endpoint:** `GET /api/1/energy_sites/{energy_site_id}/live_status`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Response:**
```json
{
  "response": {
    "timestamp": "string",
    "solar_power": 0,
    "energy_left": 0,
    "total_pack_energy": 0,
    "percentage_charged": 0,
    "backup_capable": false,
    "battery_power": 0,
    "load_power": 0,
    "grid_status": "string",
    "grid_power": 0,
    "grid_services_active": false,
    "grid_services_power": 0,
    "generator_power": 0
  }
}
```

### Get Energy History
Retrieves historical energy data for a site.

**Endpoint:** `GET /api/1/energy_sites/{energy_site_id}/calendar_history`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Query Parameters:**
- `kind` (string, required): Must be set to "energy"
- `start_date` (string, required): Start date in ISO 8601 format
- `end_date` (string, required): End date in ISO 8601 format
- `period` (string, required): Time period for aggregation. One of: "day", "week", "month", "year", "lifetime"
- `time_zone` (string, required): Time zone for the data

**Response:**
```json
{
  "response": {
    "serial_number": "string",
    "period": "string",
    "time_series": [
      {
        "timestamp": "string",
        "solar_energy_exported": 0,
        "generator_energy_exported": 0,
        "grid_energy_imported": 0,
        "grid_energy_exported_from_solar": 0,
        "grid_energy_exported_from_generator": 0,
        "grid_energy_exported_from_battery": 0,
        "battery_energy_exported": 0,
        "battery_energy_imported_from_grid": 0,
        "battery_energy_imported_from_solar": 0,
        "battery_energy_imported_from_generator": 0,
        "consumer_energy_imported_from_grid": 0,
        "consumer_energy_imported_from_solar": 0,
        "consumer_energy_imported_from_battery": 0,
        "consumer_energy_imported_from_generator": 0
      }
    ]
  }
}
```

### Get Backup History
Retrieves historical backup data for a site.

**Endpoint:** `GET /api/1/energy_sites/{energy_site_id}/calendar_history`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Query Parameters:**
- `kind` (string, required): Must be set to "backup"
- `start_date` (string, required): Start date in ISO 8601 format
- `end_date` (string, required): End date in ISO 8601 format
- `period` (string, required): Time period for aggregation. One of: "day", "week", "month", "year", "lifetime"
- `time_zone` (string, required): Time zone for the data

**Response:**
```json
{
  "response": {
    "events": [
      {
        "timestamp": "string",
        "duration": 0,
        "grid_status": "string",
        "backup_energy_exported": 0,
        "backup_energy_imported": 0,
        "grid_energy_exported": 0,
        "grid_energy_imported": 0
      }
    ]
  }
}
```

### Get Charge History
Retrieves historical charging data for a site.

**Endpoint:** `GET /api/1/energy_sites/{energy_site_id}/telemetry_history`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Query Parameters:**
- `kind` (string, required): Must be set to "charge"
- `start_date` (string, required): Start date in ISO 8601 format
- `end_date` (string, required): End date in ISO 8601 format
- `time_zone` (string, required): Time zone for the data

**Response:**
```json
{
  "response": {
    "timestamps": ["string"],
    "charge_energy_added": [0],
    "charge_energy_used": [0]
  }
}
```

### Set Backup Reserve
Sets the backup reserve percentage for an energy site.

**Endpoint:** `POST /api/1/energy_sites/{energy_site_id}/backup`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Request Body:**
```json
{
  "backup_reserve_percent": 0
}
```

**Response:**
```json
{
  "response": {
    "code": 0,
    "message": "string"
  }
}
```

### Set Grid Import/Export
Configures grid import/export settings for an energy site.

**Endpoint:** `POST /api/1/energy_sites/{energy_site_id}/grid_import_export`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Request Body:**
```json
{
  "disallow_charge_from_grid_with_solar_installed": false,
  "customer_preferred_export_rule": "string"
}
```

**Response:**
```json
{
  "response": {
    "code": 0,
    "message": "string"
  }
}
```

### Set Off-Grid Vehicle Charging Reserve
Sets the off-grid vehicle charging reserve percentage for an energy site.

**Endpoint:** `POST /api/1/energy_sites/{energy_site_id}/off_grid_vehicle_charging_reserve`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Request Body:**
```json
{
  "off_grid_vehicle_charging_reserve_percent": 0
}
```

**Response:**
```json
{
  "response": {
    "code": 0,
    "message": "string"
  }
}
```

### Set Operation Mode
Sets the operation mode for an energy site.

**Endpoint:** `POST /api/1/energy_sites/{energy_site_id}/operation`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Request Body:**
```json
{
  "default_real_mode": "string"
}
```

**Response:**
```json
{
  "response": {
    "code": 0,
    "message": "string"
  }
}
```

### Set Storm Mode
Enables or disables storm mode for an energy site.

**Endpoint:** `POST /api/1/energy_sites/{energy_site_id}/storm_mode`

**Path Parameters:**
- `energy_site_id` (integer, required): The ID of the energy site

**Request Body:**
```json
{
  "enabled": true
}
```

**Response:**
```json
{
  "response": {
    "code": 0,
    "message": "string"
  }
}
```

## Data Models

### EnergyCommandResponse
Response for commands invoked on energy sites.

```json
{
  "code": 0,
  "message": "string"
}
```

### SiteInfoResponse
Information about an energy site.

```json
{
  "id": "string",
  "site_name": "string",
  "backup_reserve_percent": 0,
  "default_real_mode": "string",
  "installation_date": "string",
  "user_settings": {
    "storm_mode_enabled": false
  },
  "components": {
    "solar": false,
    "solar_type": "string",
    "battery": false,
    "grid": false,
    "backup": false,
    "load_meter": false,
    "storm_mode_capable": false,
    "off_grid_vehicle_charging_reserve_supported": false,
    "solar_value_enabled": false,
    "set_islanding_mode_enabled": false,
    "battery_type": "string",
    "configurable": false
  },
  "version": "string",
  "battery_count": 0,
  "nameplate_power": 0,
  "nameplate_energy": 0,
  "installation_time_zone": "string",
  "max_site_meter_power_ac": 0,
  "min_site_meter_power_ac": 0.0
}
```

### LiveStatusResponse
Current status of an energy site.

```json
{
  "timestamp": "string",
  "solar_power": 0,
  "energy_left": 0,
  "total_pack_energy": 0,
  "percentage_charged": 0,
  "backup_capable": false,
  "battery_power": 0,
  "load_power": 0,
  "grid_status": "string",
  "grid_power": 0,
  "grid_services_active": false,
  "grid_services_power": 0,
  "generator_power": 0
}
```

### EnergyHistoryResponse
Historical energy data for a site.

```json
{
  "serial_number": "string",
  "period": "string",
  "time_series": [
    {
      "timestamp": "string",
      "solar_energy_exported": 0,
      "generator_energy_exported": 0,
      "grid_energy_imported": 0,
      "grid_energy_exported_from_solar": 0,
      "grid_energy_exported_from_generator": 0,
      "grid_energy_exported_from_battery": 0,
      "battery_energy_exported": 0,
      "battery_energy_imported_from_grid": 0,
      "battery_energy_imported_from_solar": 0,
      "battery_energy_imported_from_generator": 0,
      "consumer_energy_imported_from_grid": 0,
      "consumer_energy_imported_from_solar": 0,
      "consumer_energy_imported_from_battery": 0,
      "consumer_energy_imported_from_generator": 0
    }
  ]
}
```

### BackupHistoryResponse
Historical backup data for a site.

```json
{
  "events": [
    {
      "timestamp": "string",
      "duration": 0,
      "grid_status": "string",
      "backup_energy_exported": 0,
      "backup_energy_imported": 0,
      "grid_energy_exported": 0,
      "grid_energy_imported": 0
    }
  ]
}
```

### ChargeHistoryResponse
Historical charging data for a site.

```json
{
  "timestamps": ["string"],
  "charge_energy_added": [0],
  "charge_energy_used": [0]
}
```

### BackupRequest
Request to set backup reserve percentage.

```json
{
  "backup_reserve_percent": 0
}
```

### GridImportExportRequest
Request to configure grid import/export settings.

```json
{
  "disallow_charge_from_grid_with_solar_installed": false,
  "customer_preferred_export_rule": "string"
}
```

### OffGridVehicleChargingReserveRequest
Request to set off-grid vehicle charging reserve percentage.

```json
{
  "off_grid_vehicle_charging_reserve_percent": 0
}
```

### OperationRequest
Request to set operation mode.

```json
{
  "default_real_mode": "string"
}
```

### StormModeRequest
Request to enable or disable storm mode.

```json
{
  "enabled": true
}
```

## Enums

### Period
Time period for data aggregation.

- `DAY`
- `WEEK`
- `MONTH`
- `YEAR`
- `LIFETIME`

### ExportRule
Rules for exporting energy to the grid.

- `BATTERY_OK`: Export energy from the battery to the grid
- `PV_ONLY`: Only export energy from solar panels to the grid
- `NEVER`: Never export energy to the grid

### OperationMode
Operation modes for an energy site.

- `AUTONOMOUS`: Site operates autonomously
- `SELF_CONSUMPTION`: Site prioritizes self-consumption of generated energy