# Tesla Fleet API - Vehicle Endpoints Documentation

## Overview
This document provides information about the Vehicle endpoints in the Tesla Fleet API. These endpoints allow you to interact with Tesla vehicles.

Official documentation: https://developer.tesla.com/docs/fleet-api#vehicle-endpoints

## Base URL
The base URL for the Tesla Fleet API depends on the region:
- North America and Asia Pacific: `https://fleet-api.prd.na.vn.cloud.tesla.com`
- Europe, Middle East, and Africa: `https://fleet-api.prd.eu.vn.cloud.tesla.com`

## Authentication
All endpoints require OAuth 2.0 authentication with a Bearer token.

## Key Endpoints

### List Vehicles
Retrieves a list of vehicles associated with the account.

**Endpoint:** `GET /api/1/vehicles`

**Query Parameters:**
- `page` (integer, optional): Page number for pagination
- `per_page` (integer, optional): Number of items per page

**Response:**
```json
{
  "response": [
    {
      "id": 0,
      "vehicle_id": 0,
      "vin": "string",
      "display_name": "string",
      "option_codes": "string",
      "color": "string",
      "state": "string",
      "in_service": false,
      "id_s": "string",
      "calendar_enabled": false,
      "api_version": 0,
      "backseat_token": "string",
      "backseat_token_updated_at": 0
    }
  ],
  "count": 0,
  "pagination": {
    "previous": "string",
    "next": "string",
    "current": 0,
    "per_page": 0,
    "pages": 0
  }
}
```

### Get Vehicle Data
Retrieves detailed information about a specific vehicle.

**Endpoint:** `GET /api/1/vehicles/{vehicle_id}/vehicle_data`

**Path Parameters:**
- `vehicle_id` (integer, required): The ID of the vehicle

**Query Parameters:**
- `endpoints` (string, optional): Comma-separated list of data endpoints to include

**Response:**
Contains various data about the vehicle, including:
- Charge state
- Climate state
- Vehicle state
- Drive state
- GUI settings
- Vehicle configuration

### Wake Up Vehicle
Wakes up a vehicle that is in sleep mode.

**Endpoint:** `POST /api/1/vehicles/{vehicle_id}/wake_up`

**Path Parameters:**
- `vehicle_id` (integer, required): The ID of the vehicle

**Response:**
Returns the updated vehicle information.

### Get Nearby Charging Sites
Retrieves information about nearby charging sites.

**Endpoint:** `GET /api/1/vehicles/{vehicle_id}/nearby_charging_sites`

**Path Parameters:**
- `vehicle_id` (integer, required): The ID of the vehicle

**Query Parameters:**
- `count` (integer, optional): Number of results to return
- `radius` (integer, optional): Search radius in miles
- `detail` (boolean, optional): Whether to include detailed information

**Response:**
Information about nearby Superchargers and destination chargers.

## Vehicle Commands

The Tesla Fleet API provides numerous commands for controlling vehicles. These are accessed through the `/api/1/vehicles/{vehicle_id}/command/{command}` endpoint.

### Key Commands

#### Climate Control
- `auto_conditioning_start`: Start climate control
- `auto_conditioning_stop`: Stop climate control
- `set_temps`: Set temperature
- `set_preconditioning_max`: Enable max preconditioning
- `remote_seat_heater_request`: Control seat heaters
- `remote_steering_wheel_heater_request`: Control steering wheel heater

#### Doors and Locks
- `door_lock`: Lock doors
- `door_unlock`: Unlock doors
- `actuate_trunk`: Open/close trunk
- `window_control`: Control windows
- `sun_roof_control`: Control sunroof

#### Charging
- `charge_port_door_open`: Open charge port
- `charge_port_door_close`: Close charge port
- `charge_start`: Start charging
- `charge_stop`: Stop charging
- `charge_standard`: Set charge limit to standard
- `charge_max_range`: Set charge limit to max range
- `set_charge_limit`: Set specific charge limit
- `set_charging_amps`: Set charging current

#### Media
- `media_toggle_playback`: Play/pause media
- `media_next_track`: Next track
- `media_prev_track`: Previous track
- `media_next_fav`: Next favorite
- `media_prev_fav`: Previous favorite
- `media_volume_up`: Increase volume
- `media_volume_down`: Decrease volume

#### Security
- `speed_limit_set_limit`: Set speed limit
- `speed_limit_activate`: Activate speed limit
- `speed_limit_deactivate`: Deactivate speed limit
- `set_valet_mode`: Enable/disable valet mode
- `reset_valet_pin`: Reset valet PIN
- `set_sentry_mode`: Enable/disable sentry mode

#### Navigation
- `share`: Send destination to vehicle
- `navigation_request`: Request navigation to GPS coordinates
- `remote_boombox`: Play sounds through external speaker

## Command Signing

Some commands require cryptographic signing for security. The signing process involves:

1. Creating a command message
2. Signing the message with a private key
3. Sending the signed message to the vehicle

The `signed_command` endpoint is used for sending signed commands.

## Data Models

### Vehicle
Basic information about a Tesla vehicle.

### VehicleData
Comprehensive data about a vehicle's state and configuration.

### VehicleCommandResponse
Response for vehicle commands.

### NearbyChargingSitesResponse
Information about nearby charging locations.

## Enums

### VehicleState
- `online`: Vehicle is online and ready to receive commands
- `asleep`: Vehicle is asleep and needs to be woken up
- `offline`: Vehicle is offline and cannot receive commands

### ChargingState
- `Charging`: Vehicle is currently charging
- `Stopped`: Charging is stopped
- `Complete`: Charging is complete
- `Disconnected`: Vehicle is not connected to a charger