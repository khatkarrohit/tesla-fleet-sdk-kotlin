# Tesla Fleet API - Charging Endpoints Documentation

## Overview
This document provides information about the Charging endpoints in the Tesla Fleet API. These endpoints allow you to retrieve information about charging sessions and invoices for Tesla vehicles.

Official documentation: https://developer.tesla.com/docs/fleet-api#charging-endpoints

## Base URL
The base URL for the Tesla Fleet API depends on the region:
- North America and Asia Pacific: `https://fleet-api.prd.na.vn.cloud.tesla.com`
- Europe, Middle East, and Africa: `https://fleet-api.prd.eu.vn.cloud.tesla.com`

## Authentication
All endpoints require OAuth 2.0 authentication with a Bearer token.

## Endpoints

### Get Charging History
Retrieves charging history for a specific vehicle.

**Endpoint:** `GET /api/1/charging/history`

**Query Parameters:**
- `vin` (string, required): Vehicle Identification Number
- `startTime` (string, required): Start time in ISO 8601 format
- `endTime` (string, required): End time in ISO 8601 format
- `pageNumber` (integer, required): Page number for pagination
- `pageSize` (integer, required): Number of items per page
- `sortBy` (string, required): Field to sort by
- `sortOrder` (string, required): Sort order (ASC or DESC)

**Response:**
```json
{
  "data": [
    {
      "sessionId": 0,
      "vin": "string",
      "siteLocationName": "string",
      "chargeStartDateTime": "string",
      "chargeStopDateTime": "string",
      "unlatchDateTime": "string",
      "countryCode": "string",
      "fees": [
        {
          "sessionFeeId": 0,
          "feeType": "string",
          "currencyCode": "string",
          "pricingType": "string",
          "rateBase": 0.0,
          "rateTier1": 0,
          "rateTier2": 0,
          "rateTier3": 0,
          "rateTier4": 0,
          "usageBase": 0,
          "usageTier1": 0,
          "usageTier2": 0,
          "usageTier3": 0,
          "usageTier4": 0,
          "totalBase": 0.0,
          "totalTier1": 0,
          "totalTier2": 0,
          "totalTier3": 0,
          "totalTier4": 0,
          "totalDue": 0.0,
          "netDue": 0.0,
          "uom": "string",
          "isPaid": false,
          "status": "string"
        }
      ],
      "billingType": "string",
      "invoices": [
        {
          "fileName": "string",
          "contentId": "string",
          "invoiceType": "string"
        }
      ],
      "vehicleMakeType": "string"
    }
  ],
  "totalResults": 0
}
```

### Get Charging Invoice
Retrieves a specific charging invoice.

**Endpoint:** `GET /api/1/charging/invoice/{id}`

**Path Parameters:**
- `id` (string, required): Invoice ID

**Response:**
Returns the invoice document (typically a PDF).

### Get Charging Sessions
Retrieves charging sessions for a specific vehicle.

**Endpoint:** `GET /api/1/charging/sessions`

**Query Parameters:**
- `vin` (string, required): Vehicle Identification Number
- `dateFrom` (string, required): Start date in ISO 8601 format
- `dateTo` (string, required): End date in ISO 8601 format
- `limit` (integer, required): Maximum number of sessions to return
- `offset` (integer, required): Offset for pagination

**Response:**
```json
{
  "count": 0,
  "results": [
    {
      "id": "string",
      "vehicle_id": "string",
      "start_date": "string",
      "end_date": "string",
      "charge_energy_added": 0.0,
      "charge_energy_used": 0.0,
      "charge_miles_added_rated": 0.0,
      "charge_miles_added_ideal": 0.0,
      "max_power": 0.0,
      "charge_rate_miles_added": 0.0,
      "charge_rate_miles_added_ideal": 0.0,
      "charge_rate_miles_added_rated": 0.0,
      "charge_duration_sec": 0,
      "fast_charger_type": "string",
      "fast_charger_present": false,
      "conn_charge_cable": "string",
      "trip_charging": false,
      "max_range_charge": false,
      "charging_sites": [
        {
          "name": "string",
          "id": "string",
          "address": {
            "street": "string",
            "city": "string",
            "state": "string",
            "country": "string",
            "zip": "string"
          },
          "geo": {
            "latitude": 0.0,
            "longitude": 0.0
          },
          "amenities": [
            "string"
          ],
          "billing": {
            "total": 0.0,
            "currency": "string",
            "subtotal": 0.0,
            "tax": 0.0,
            "paid": false,
            "invoice_url": "string"
          }
        }
      ]
    }
  ]
}
```

## Data Models

### ChargingHistoryResponse
Response for the getChargingHistory endpoint.

```json
{
  "data": [
    {
      "sessionId": 0,
      "vin": "string",
      "siteLocationName": "string",
      "chargeStartDateTime": "string",
      "chargeStopDateTime": "string",
      "unlatchDateTime": "string",
      "countryCode": "string",
      "fees": [
        {
          "sessionFeeId": 0,
          "feeType": "string",
          "currencyCode": "string",
          "pricingType": "string",
          "rateBase": 0.0,
          "rateTier1": 0,
          "rateTier2": 0,
          "rateTier3": 0,
          "rateTier4": 0,
          "usageBase": 0,
          "usageTier1": 0,
          "usageTier2": 0,
          "usageTier3": 0,
          "usageTier4": 0,
          "totalBase": 0.0,
          "totalTier1": 0,
          "totalTier2": 0,
          "totalTier3": 0,
          "totalTier4": 0,
          "totalDue": 0.0,
          "netDue": 0.0,
          "uom": "string",
          "isPaid": false,
          "status": "string"
        }
      ],
      "billingType": "string",
      "invoices": [
        {
          "fileName": "string",
          "contentId": "string",
          "invoiceType": "string"
        }
      ],
      "vehicleMakeType": "string"
    }
  ],
  "totalResults": 0
}
```

### ChargingSessionsResponse
Response for the getChargingSessions endpoint.

```json
{
  "count": 0,
  "results": [
    {
      "id": "string",
      "vehicle_id": "string",
      "start_date": "string",
      "end_date": "string",
      "charge_energy_added": 0.0,
      "charge_energy_used": 0.0,
      "charge_miles_added_rated": 0.0,
      "charge_miles_added_ideal": 0.0,
      "max_power": 0.0,
      "charge_rate_miles_added": 0.0,
      "charge_rate_miles_added_ideal": 0.0,
      "charge_rate_miles_added_rated": 0.0,
      "charge_duration_sec": 0,
      "fast_charger_type": "string",
      "fast_charger_present": false,
      "conn_charge_cable": "string",
      "trip_charging": false,
      "max_range_charge": false,
      "charging_sites": [
        {
          "name": "string",
          "id": "string",
          "address": {
            "street": "string",
            "city": "string",
            "state": "string",
            "country": "string",
            "zip": "string"
          },
          "geo": {
            "latitude": 0.0,
            "longitude": 0.0
          },
          "amenities": [
            "string"
          ],
          "billing": {
            "total": 0.0,
            "currency": "string",
            "subtotal": 0.0,
            "tax": 0.0,
            "paid": false,
            "invoice_url": "string"
          }
        }
      ]
    }
  ]
}
```

## Enums

### SortableField
Fields that can be used for sorting charging history.

- `SESSION_ID`: Sort by session ID
- `VIN`: Sort by vehicle identification number
- `SITE_LOCATION_NAME`: Sort by charging site location name
- `CHARGE_START_DATE_TIME`: Sort by charge start date/time
- `CHARGE_STOP_DATE_TIME`: Sort by charge stop date/time
- `UNLATCH_DATE_TIME`: Sort by unlatch date/time
- `COUNTRY_CODE`: Sort by country code
- `BILLING_TYPE`: Sort by billing type
- `VEHICLE_MAKE_TYPE`: Sort by vehicle make/type

### SortOrder
Order for sorting results.

- `ASC`: Ascending order
- `DESC`: Descending order