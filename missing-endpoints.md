# Missing Endpoints in OpenAPI Specification

This document lists the endpoints that are missing from the current OpenAPI specification, organized by API domain.

## Energy Endpoints

1. `GET /api/1/energy_sites/{energy_site_id}/calendar_history?kind=backup` - Returns backup history
2. `GET /api/1/energy_sites/{energy_site_id}/telemetry_history?kind=charge` - Returns charging history
3. `GET /api/1/energy_sites/{energy_site_id}/calendar_history?kind=energy` - Returns energy history
4. `POST /api/1/energy_sites/{energy_site_id}/grid_import_export` - Configure grid import/export settings
5. `POST /api/1/energy_sites/{energy_site_id}/off_grid_vehicle_charging_reserve` - Adjust off-grid vehicle charging reserve
6. `POST /api/1/energy_sites/{energy_site_id}/operation` - Set the site's mode
7. `GET /api/1/products` - Returns products mapped to user
8. `POST /api/1/energy_sites/{energy_site_id}/storm_mode` - Enable/disable storm mode

## Vehicle Endpoints

1. `POST /api/1/vehicles/fleet_telemetry_config` - Configure vehicles to connect to a self-hosted fleet-telemetry server
2. `DELETE /api/1/vehicles/{vehicle_tag}/fleet_telemetry_config` - Remove a fleet telemetry configuration
3. `GET /api/1/vehicles/{vehicle_tag}/fleet_telemetry_config` - Fetch a vehicle's fleet telemetry config
4. `POST /api/1/vehicles/fleet_telemetry_config_jws` - Configure vehicles using a signed configuration token
5. `GET /api/1/vehicles/{vehicle_tag}/fleet_telemetry_errors` - Get recent fleet telemetry errors
6. `GET /api/1/vehicles/{vehicle_tag}/mobile_enabled` - Check if mobile access is enabled
7. `GET /api/1/vehicles/{vehicle_tag}/nearby_charging_sites` - Get charging sites near the vehicle
8. `GET /api/1/dx/vehicles/options?vin={vin}` - Get vehicle option details
9. `GET /api/1/vehicles/{vehicle_tag}/recent_alerts` - Get list of recent alerts
10. `GET /api/1/vehicles/{vehicle_tag}/release_notes` - Get firmware release notes
11. `GET /api/1/vehicles/{vehicle_tag}/service_data` - Get service data
12. `GET /api/1/vehicles/{vehicle_tag}/vehicle_data` - Get vehicle data
13. `GET /api/1/vehicles/{vehicle_tag}/eligible_upgrades` - Get eligible upgrades
14. `GET /api/1/vehicles/{vehicle_tag}/eligible_subscriptions` - Get eligible subscriptions
15. `GET /api/1/vehicles/{vehicle_tag}/warranty_details` - Get warranty details
16. `GET /api/1/vehicles/{vehicle_tag}/drivers` - Get drivers
17. `POST /api/1/vehicles/{vehicle_tag}/drivers/{user_id}` - Remove driver
18. `GET /api/1/vehicles/{vehicle_tag}/fleet_status` - Get fleet status

## Charging Endpoints

1. `GET /api/1/charging/history` - Retrieves charging history
2. `GET /api/1/charging/invoice/{id}` - Retrieves a charging invoice
3. `GET /api/1/charging/sessions` - Retrieves charging sessions

## User Endpoints

1. `GET /api/1/users/feature_config` - Returns custom feature flags for a user
2. `GET /api/1/users/orders` - Returns the active orders for a user
3. `GET /api/1/users/region` - Returns a user's region and appropriate fleet-api base URL
4. `GET /api/1/users/backup_key` - Returns a backup key for the authenticated user

## Partner Endpoints

1. `GET /api/1/partner_accounts/public_key?domain={domain}` - Returns the public key associated with a domain
2. `POST /api/1/partner_accounts` - Registers an existing account for API access

## Vehicle Commands

1. `POST /api/1/vehicles/{vehicle_tag}/command/actuate_trunk` - Controls the front or rear trunk
2. `POST /api/1/vehicles/{vehicle_tag}/command/add_charge_schedule` - Add a schedule for vehicle charging
3. `POST /api/1/vehicles/{vehicle_tag}/command/add_precondition_schedule` - Add or modify a preconditioning schedule
4. `POST /api/1/vehicles/{vehicle_tag}/command/adjust_volume` - Adjusts vehicle media playback volume
5. `POST /api/1/vehicles/{vehicle_tag}/command/auto_conditioning_start` - Starts climate preconditioning
6. `POST /api/1/vehicles/{vehicle_tag}/command/auto_conditioning_stop` - Stops climate preconditioning
7. `POST /api/1/vehicles/{vehicle_tag}/command/cancel_software_update` - Cancels the countdown to install the vehicle software update
8. `POST /api/1/vehicles/{vehicle_tag}/command/charge_max_range` - Charges in max range mode
9. `POST /api/1/vehicles/{vehicle_tag}/command/charge_port_door_close` - Closes the charge port door
10. `POST /api/1/vehicles/{vehicle_tag}/command/charge_port_door_open` - Opens the charge port door
11. `POST /api/1/vehicles/{vehicle_tag}/command/charge_standard` - Charges in Standard mode
12. `POST /api/1/vehicles/{vehicle_tag}/command/charge_start` - Starts charging the vehicle
13. `POST /api/1/vehicles/{vehicle_tag}/command/charge_stop` - Stops charging the vehicle
14. `POST /api/1/vehicles/{vehicle_tag}/command/clear_pin_to_drive_admin` - Deactivates PIN to Drive
15. `POST /api/1/vehicles/{vehicle_tag}/command/door_lock` - Locks the vehicle
16. `POST /api/1/vehicles/{vehicle_tag}/command/door_unlock` - Unlocks the vehicle
17. `POST /api/1/vehicles/{vehicle_tag}/command/erase_user_data` - Erases user's data from the user interface
18. `POST /api/1/vehicles/{vehicle_tag}/command/flash_lights` - Briefly flashes the vehicle headlights
19. `POST /api/1/vehicles/{vehicle_tag}/command/guest_mode` - Restricts certain vehicle UI functionality from guest users
20. `POST /api/1/vehicles/{vehicle_tag}/command/honk_horn` - Honks the horn
21. `POST /api/1/vehicles/{vehicle_tag}/command/media_next_fav` - Next favorite
22. `POST /api/1/vehicles/{vehicle_tag}/command/media_next_track` - Next track
23. `POST /api/1/vehicles/{vehicle_tag}/command/media_prev_fav` - Previous favorite
24. `POST /api/1/vehicles/{vehicle_tag}/command/media_prev_track` - Previous track
25. `POST /api/1/vehicles/{vehicle_tag}/command/media_toggle_playback` - Play/pause media
26. `POST /api/1/vehicles/{vehicle_tag}/command/media_volume_down` - Decrease volume
27. `POST /api/1/vehicles/{vehicle_tag}/command/media_volume_up` - Increase volume
28. `POST /api/1/vehicles/{vehicle_tag}/command/navigation_request` - Request navigation to GPS coordinates
29. `POST /api/1/vehicles/{vehicle_tag}/command/remote_boombox` - Play sounds through external speaker
30. `POST /api/1/vehicles/{vehicle_tag}/command/remote_seat_heater_request` - Control seat heaters
31. `POST /api/1/vehicles/{vehicle_tag}/command/remote_steering_wheel_heater_request` - Control steering wheel heater
32. `POST /api/1/vehicles/{vehicle_tag}/command/set_bioweapon_mode` - Enable/disable bioweapon defense mode
33. `POST /api/1/vehicles/{vehicle_tag}/command/set_cabin_overheat_protection` - Enable/disable cabin overheat protection
34. `POST /api/1/vehicles/{vehicle_tag}/command/set_charge_limit` - Set specific charge limit
35. `POST /api/1/vehicles/{vehicle_tag}/command/set_charging_amps` - Set charging current
36. `POST /api/1/vehicles/{vehicle_tag}/command/set_climate_keeper_mode` - Set climate keeper mode
37. `POST /api/1/vehicles/{vehicle_tag}/command/set_pin_to_drive` - Enable/disable PIN to Drive
38. `POST /api/1/vehicles/{vehicle_tag}/command/set_preconditioning_max` - Enable max preconditioning
39. `POST /api/1/vehicles/{vehicle_tag}/command/set_scheduled_charging` - Enable/disable scheduled charging
40. `POST /api/1/vehicles/{vehicle_tag}/command/set_scheduled_departure` - Enable/disable scheduled departure
41. `POST /api/1/vehicles/{vehicle_tag}/command/set_sentry_mode` - Enable/disable sentry mode
42. `POST /api/1/vehicles/{vehicle_tag}/command/set_temps` - Set temperature
43. `POST /api/1/vehicles/{vehicle_tag}/command/set_valet_mode` - Enable/disable valet mode
44. `POST /api/1/vehicles/{vehicle_tag}/command/share` - Send destination to vehicle
45. `POST /api/1/vehicles/{vehicle_tag}/command/speed_limit_activate` - Activate speed limit
46. `POST /api/1/vehicles/{vehicle_tag}/command/speed_limit_deactivate` - Deactivate speed limit
47. `POST /api/1/vehicles/{vehicle_tag}/command/speed_limit_set_limit` - Set speed limit
48. `POST /api/1/vehicles/{vehicle_tag}/command/sun_roof_control` - Control sunroof
49. `POST /api/1/vehicles/{vehicle_tag}/command/window_control` - Control windows
50. `POST /api/1/vehicles/{vehicle_tag}/command/signed_command` - Send a signed command to the vehicle

## Additional Schemas Needed

1. Energy-related schemas:
   - BackupHistoryResponse
   - ChargeHistoryResponse
   - EnergyHistoryResponse
   - GridImportExportRequest
   - OffGridVehicleChargingReserveRequest
   - OperationRequest
   - StormModeRequest

2. Vehicle-related schemas:
   - FleetTelemetryConfig
   - FleetTelemetryResponse
   - FleetTelemetryModifyConfigResponse
   - FleetTelemetryErrorsResponse
   - NearbyChargingSitesResponse
   - OptionsResponse
   - RecentAlertsResponse
   - ReleaseNotesResponse
   - ServiceDataResponse
   - VehicleDataResponse
   - EligibleUpgradesResponse
   - EligibleSubscriptionsResponse
   - WarrantyDetailsResponse
   - Driver
   - FleetStatusResponse

3. Charging-related schemas:
   - ChargingHistoryResponse
   - ChargingSessionsResponse

4. User-related schemas:
   - FeatureConfigResponse
   - OrderResponse
   - RegionResponse
   - BackupKeyResponse

5. Partner-related schemas:
   - PublicKeyResponse
   - PartnerAccountRequest

6. Vehicle Command-related schemas:
   - Various request and response schemas for each command