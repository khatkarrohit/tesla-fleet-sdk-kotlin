# Tesla Fleet API OpenAPI Specification Update Summary

## Overview
The Tesla Fleet API OpenAPI specification has been updated to include all endpoints and schemas documented in the offline documentation stored in the `tesla_api` folder.

- **Original specification**: ~550 lines
- **Updated specification**: 2889 lines
- **Total endpoints**: 39 operation IDs
- **API domains covered**: 7 (Charging, Energy, Vehicle, Vehicle Command, User, Partner, OAuth)

## Added API Domains and Endpoints

### Charging Endpoints (Previously Missing)
- `GET /api/1/charging/history` - Get charging history
- `GET /api/1/charging/invoice/{id}` - Get charging invoice
- `GET /api/1/charging/sessions` - Get charging sessions

### Energy Endpoints (Added to Existing)
- `GET /api/1/energy_sites/{energy_site_id}/calendar_history` - Get energy/backup history
- `GET /api/1/energy_sites/{energy_site_id}/telemetry_history` - Get charge history
- `POST /api/1/energy_sites/{energy_site_id}/grid_import_export` - Configure grid settings
- `POST /api/1/energy_sites/{energy_site_id}/off_grid_vehicle_charging_reserve` - Set charging reserve
- `POST /api/1/energy_sites/{energy_site_id}/operation` - Set operation mode
- `POST /api/1/energy_sites/{energy_site_id}/storm_mode` - Enable/disable storm mode

### Vehicle Endpoints and Commands
- `GET /api/1/vehicles/{vehicle_id}/vehicle_data` - Get detailed vehicle data
- `GET /api/1/vehicles/{vehicle_id}/nearby_charging_sites` - Get nearby charging sites
- Added vehicle commands for climate control, doors, charging, security, and navigation

### User Endpoints
- `GET /api/1/users/backup_key` - Get backup key
- `GET /api/1/users/feature_config` - Get feature configuration
- `GET /api/1/users/orders` - Get orders
- `GET /api/1/users/region` - Get region information

### Partner Endpoints (Previously Missing)
- `GET /api/1/partner_accounts/public_key` - Get public key for a domain
- `POST /api/1/partner_accounts` - Register partner account

### Authentication Endpoints
- `GET /oauth2/v3/authorize` - Authorize user
- `POST /oauth2/v3/revoke` - Revoke token

## Added Schemas
- **Charging**: ChargingHistoryResponse, ChargingSessionsResponse
- **Energy**: EnergyHistoryResponse, BackupHistoryResponse, ChargeHistoryResponse, etc.
- **Vehicle**: VehicleData (comprehensive schema with all vehicle states), NearbyChargingSitesResponse
- **User**: BackupKeyResponse, FeatureConfigResponse, Order, RegionResponse
- **Partner**: PublicKeyResponse, PartnerRegistrationRequest, PartnerRegistrationResponse

## Security Schemes
Added `PartnerOAuth2` security scheme for partner authentication.

## Validation Results
The updated specification was manually validated for:
- Structure consistency
- Naming conventions
- Valid schema references
- OpenAPI 3.0.3 compliance

The specification now provides a comprehensive, machine-readable description of the Tesla Fleet API that accurately reflects the endpoints and schemas documented in the offline documentation.