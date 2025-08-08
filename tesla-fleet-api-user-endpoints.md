# Tesla Fleet API - User Endpoints Documentation

## Overview
This document provides information about the User endpoints in the Tesla Fleet API. These endpoints allow you to retrieve information about the authenticated user, their feature configuration, and orders.

Official documentation: https://developer.tesla.com/docs/fleet-api#user-endpoints

## Base URL
The base URL for the Tesla Fleet API depends on the region:
- North America and Asia Pacific: `https://fleet-api.prd.na.vn.cloud.tesla.com`
- Europe, Middle East, and Africa: `https://fleet-api.prd.eu.vn.cloud.tesla.com`

## Authentication
All endpoints require OAuth 2.0 authentication with a Bearer token.

## Endpoints

### Get User Information
Retrieves information about the authenticated user.

**Endpoint:** `GET /api/1/users/me`

**Response:**
```json
{
  "response": {
    "email": "string",
    "full_name": "string",
    "profile_image_url": "string"
  }
}
```

### Get Backup Key
Retrieves a backup key for the authenticated user.

**Endpoint:** `GET /api/1/users/backup_key`

**Response:**
```json
{
  "response": {
    "public_key": "string"
  }
}
```

### Get Feature Configuration
Retrieves feature configuration for the authenticated user.

**Endpoint:** `GET /api/1/users/feature_config`

**Response:**
```json
{
  "response": {
    "premium_connectivity_eligible": false,
    "premium_connectivity_enabled": false,
    "premium_connectivity_trial_active": false,
    "premium_connectivity_trial_eligible": false,
    "premium_connectivity_trial_expired": false,
    "premium_connectivity_trial_expiry_time": 0,
    "supercharger_billing_eligible": false,
    "supercharger_billing_enabled": false,
    "supercharger_idle_fee_exemption_enabled": false,
    "supercharger_idle_fee_exemption_expiry_time": 0,
    "supercharger_idle_fee_exemption_max_power": 0,
    "supercharger_idle_fee_exemption_min_power": 0,
    "supercharger_idle_fee_exemption_min_power_dc": 0,
    "supercharger_idle_fee_exemption_min_power_urban": 0,
    "tesla_app_access_enabled": false,
    "tesla_app_access_pin_required": false,
    "tesla_app_access_pin_reset_required": false,
    "tesla_app_access_vehicle_data_sharing_enabled": false,
    "tesla_app_access_vehicle_data_sharing_opt_in_required": false,
    "tesla_app_access_vehicle_data_sharing_reset_required": false,
    "tesla_app_access_vehicle_security_enabled": false,
    "tesla_app_access_vehicle_security_opt_in_required": false,
    "tesla_app_access_vehicle_security_reset_required": false
  }
}
```

### Get Orders
Retrieves orders for the authenticated user.

**Endpoint:** `GET /api/1/users/orders`

**Response:**
```json
{
  "response": [
    {
      "name": "string",
      "model": "string",
      "option_codes": "string",
      "price": 0,
      "purchase_price": 0,
      "order_number": "string",
      "delivery_date": "string",
      "delivery_date_ts": 0,
      "is_test_drive": false,
      "is_marketing_vehicle": false,
      "is_demo_vehicle": false,
      "is_inventory_vehicle": false,
      "is_used_vehicle": false,
      "is_third_party_vehicle": false,
      "is_service_loaner": false,
      "is_paid": false,
      "is_cancelled": false,
      "is_deleted": false,
      "is_hidden": false,
      "is_trade_in": false,
      "is_trade_in_credit": false,
      "is_trade_in_credit_applied": false,
      "is_trade_in_credit_applied_to_down_payment": false,
      "is_trade_in_credit_applied_to_final_payment": false,
      "is_trade_in_credit_applied_to_monthly_payment": false,
      "is_trade_in_credit_applied_to_taxes": false,
      "is_trade_in_credit_applied_to_fees": false,
      "is_trade_in_credit_applied_to_accessories": false,
      "is_trade_in_credit_applied_to_other": false
    }
  ]
}
```

### Get Region
Retrieves region information for the authenticated user.

**Endpoint:** `GET /api/1/users/region`

**Response:**
```json
{
  "response": {
    "region": "string",
    "language": "string",
    "calendar_format": "string",
    "charge_unit": "string",
    "date_format": "string",
    "distance_unit": "string",
    "time_format": "string",
    "temp_unit": "string"
  }
}
```

## Data Models

### MeResponse
Information about the authenticated user.

```json
{
  "email": "string",
  "full_name": "string",
  "profile_image_url": "string"
}
```

### BackupKeyResponse
Backup key for the authenticated user.

```json
{
  "public_key": "string"
}
```

### FeatureConfigResponse
Feature configuration for the authenticated user.

```json
{
  "premium_connectivity_eligible": false,
  "premium_connectivity_enabled": false,
  "premium_connectivity_trial_active": false,
  "premium_connectivity_trial_eligible": false,
  "premium_connectivity_trial_expired": false,
  "premium_connectivity_trial_expiry_time": 0,
  "supercharger_billing_eligible": false,
  "supercharger_billing_enabled": false,
  "supercharger_idle_fee_exemption_enabled": false,
  "supercharger_idle_fee_exemption_expiry_time": 0,
  "supercharger_idle_fee_exemption_max_power": 0,
  "supercharger_idle_fee_exemption_min_power": 0,
  "supercharger_idle_fee_exemption_min_power_dc": 0,
  "supercharger_idle_fee_exemption_min_power_urban": 0,
  "tesla_app_access_enabled": false,
  "tesla_app_access_pin_required": false,
  "tesla_app_access_pin_reset_required": false,
  "tesla_app_access_vehicle_data_sharing_enabled": false,
  "tesla_app_access_vehicle_data_sharing_opt_in_required": false,
  "tesla_app_access_vehicle_data_sharing_reset_required": false,
  "tesla_app_access_vehicle_security_enabled": false,
  "tesla_app_access_vehicle_security_opt_in_required": false,
  "tesla_app_access_vehicle_security_reset_required": false
}
```

### Order
Information about a user's order.

```json
{
  "name": "string",
  "model": "string",
  "option_codes": "string",
  "price": 0,
  "purchase_price": 0,
  "order_number": "string",
  "delivery_date": "string",
  "delivery_date_ts": 0,
  "is_test_drive": false,
  "is_marketing_vehicle": false,
  "is_demo_vehicle": false,
  "is_inventory_vehicle": false,
  "is_used_vehicle": false,
  "is_third_party_vehicle": false,
  "is_service_loaner": false,
  "is_paid": false,
  "is_cancelled": false,
  "is_deleted": false,
  "is_hidden": false,
  "is_trade_in": false,
  "is_trade_in_credit": false,
  "is_trade_in_credit_applied": false,
  "is_trade_in_credit_applied_to_down_payment": false,
  "is_trade_in_credit_applied_to_final_payment": false,
  "is_trade_in_credit_applied_to_monthly_payment": false,
  "is_trade_in_credit_applied_to_taxes": false,
  "is_trade_in_credit_applied_to_fees": false,
  "is_trade_in_credit_applied_to_accessories": false,
  "is_trade_in_credit_applied_to_other": false
}
```

### RegionResponse
Region information for the authenticated user.

```json
{
  "region": "string",
  "language": "string",
  "calendar_format": "string",
  "charge_unit": "string",
  "date_format": "string",
  "distance_unit": "string",
  "time_format": "string",
  "temp_unit": "string"
}
```