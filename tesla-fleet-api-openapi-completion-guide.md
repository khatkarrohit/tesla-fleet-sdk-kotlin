# Tesla Fleet API OpenAPI Specification Completion Guide

This guide provides instructions for completing the Tesla Fleet API OpenAPI specification by adding missing endpoints and schemas identified in the offline documentation.

## Overview

The current Tesla Fleet API OpenAPI specification (`tesla-fleet-api-openapi.yaml`) includes only a subset of the endpoints and schemas available in the Tesla Fleet API. This guide will help you complete the specification by adding the missing endpoints and schemas.

The offline documentation in the `tesla_api` folder contains HTML files for various API domains, including:

- Energy Endpoints
- Vehicle Endpoints
- Charging Endpoints
- User Endpoints
- Partner Endpoints
- Vehicle Commands

By comparing the offline documentation with the current OpenAPI specification, we can identify missing endpoints and schemas and add them to the specification.

## Prerequisites

Before starting, make sure you have:

1. The current Tesla Fleet API OpenAPI specification (`tesla-fleet-api-openapi.yaml`)
2. Access to the offline documentation in the `tesla_api` folder
3. Basic knowledge of the OpenAPI 3.0.3 specification format
4. An OpenAPI editor or validator (optional but recommended)

## Step 1: Identify Missing Endpoints

For each API domain, compare the endpoints in the offline documentation with those in the current OpenAPI specification. Make a list of missing endpoints, including:

- HTTP method (GET, POST, PUT, DELETE)
- Path
- Summary
- Description
- Parameters
- Request body (if applicable)
- Response format

## Step 2: Identify Missing Schemas

For each missing endpoint, identify the schemas used in the request and response bodies. Make a list of missing schemas, including:

- Schema name
- Properties
- Required fields
- Data types
- Descriptions

## Step 3: Add Missing Schemas

Add the missing schemas to the `components.schemas` section of the OpenAPI specification. Follow the existing schema format and naming conventions.

Example:

```yaml
components:
  schemas:
    # Existing schemas...
    
    # New schema
    EnergyHistoryResponse:
      type: object
      properties:
        serial_number:
          type: string
          description: Serial number of the energy site
        period:
          type: string
          description: Time period for the data
        time_series:
          type: array
          description: Time series data
          items:
            type: object
            properties:
              timestamp:
                type: string
                description: Timestamp for the data point
              solar_energy_exported:
                type: number
                description: Solar energy exported in watt-hours
              # Additional properties...
```

## Step 4: Add Missing Endpoints

Add the missing endpoints to the `paths` section of the OpenAPI specification. Follow the existing endpoint format and naming conventions.

Example:

```yaml
paths:
  # Existing endpoints...
  
  # New endpoint
  /api/1/energy_sites/{energy_site_id}/calendar_history:
    get:
      summary: Get Energy History
      description: Retrieves historical energy data for a site
      operationId: getEnergyHistory
      tags:
        - Energy
      parameters:
        - name: energy_site_id
          in: path
          required: true
          schema:
            type: integer
          description: The ID of the energy site
        - name: kind
          in: query
          required: true
          schema:
            type: string
            enum: [energy]
          description: Must be set to "energy"
        - name: start_date
          in: query
          required: true
          schema:
            type: string
          description: Start date in ISO 8601 format
        - name: end_date
          in: query
          required: true
          schema:
            type: string
          description: End date in ISO 8601 format
        - name: period
          in: query
          required: true
          schema:
            type: string
            enum: [day, week, month, year, lifetime]
          description: Time period for aggregation
        - name: time_zone
          in: query
          required: true
          schema:
            type: string
          description: Time zone for the data
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  response:
                    $ref: '#/components/schemas/EnergyHistoryResponse'
```

## Step 5: Validate the Specification

After adding the missing endpoints and schemas, validate the OpenAPI specification to ensure it follows the OpenAPI 3.0.3 standard and is free of errors. You can use tools like:

- Swagger Editor (https://editor.swagger.io/)
- swagger-cli (`swagger-cli validate tesla-fleet-api-openapi.yaml`)
- Spectral (`spectral lint tesla-fleet-api-openapi.yaml`)

## Step 6: Test the Specification

Test the completed OpenAPI specification by:

1. Generating client libraries using OpenAPI Generator
2. Creating API documentation using Swagger UI or ReDoc
3. Testing the API endpoints using Postman or Insomnia

## Examples

The file `tesla-fleet-api-openapi-examples.yaml` contains examples of how to add missing endpoints and schemas to the OpenAPI specification. These examples cover:

1. Energy Endpoints:
   - GET /api/1/energy_sites/{energy_site_id}/calendar_history - Get Energy History
   - POST /api/1/energy_sites/{energy_site_id}/grid_import_export - Configure Grid Import/Export

2. Vehicle Endpoints:
   - GET /api/1/vehicles/{vehicle_id}/vehicle_data - Get Vehicle Data
   - GET /api/1/vehicles/{vehicle_id}/nearby_charging_sites - Get Nearby Charging Sites

3. Charging Endpoints:
   - GET /api/1/charging/history - Get Charging History

4. User Endpoints:
   - GET /api/1/users/feature_config - Get Feature Configuration
   - GET /api/1/users/region - Get Region

5. Partner Endpoints:
   - GET /api/1/partner_accounts/public_key - Get Public Key

6. Vehicle Command Endpoints:
   - POST /api/1/vehicles/{vehicle_id}/command/door_lock - Lock Doors
   - POST /api/1/vehicles/{vehicle_id}/command/door_unlock - Unlock Doors
   - POST /api/1/vehicles/{vehicle_id}/command/auto_conditioning_start - Start Climate Control

## Tips

1. **Consistency**: Maintain consistency with the existing specification in terms of naming conventions, parameter types, and response formats.

2. **References**: Use `$ref` to reference schemas instead of duplicating them.

3. **Documentation**: Include detailed descriptions for endpoints, parameters, and schemas to make the specification more useful.

4. **Validation**: Regularly validate the specification to catch errors early.

5. **Incremental Updates**: Add endpoints and schemas incrementally, validating after each addition.

## Conclusion

Completing the Tesla Fleet API OpenAPI specification will provide a comprehensive, machine-readable description of the API that can be used to generate client libraries, API documentation, and test cases. By following this guide and using the provided examples, you can add the missing endpoints and schemas to create a complete OpenAPI specification.