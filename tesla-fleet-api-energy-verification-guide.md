# Tesla Fleet API - Energy Endpoints Verification Guide

## Overview

This guide provides a structured approach for manually verifying the accuracy of our Tesla Fleet API Energy Endpoints documentation against the official Tesla documentation. Since automated verification is not possible due to access restrictions on the official documentation website, this manual verification process is essential to ensure our documentation remains accurate and up-to-date.

## Verification Process

1. Access the official Tesla Fleet API Energy Endpoints documentation at: https://developer.tesla.com/docs/fleet-api/endpoints/energy
2. Compare each section of our documentation with the corresponding section in the official documentation
3. Use the checklist below to ensure all aspects are verified
4. Document any discrepancies or missing information
5. Update our documentation as needed

## Verification Checklist

### General Information

- [ ] Verify the base URLs are correct
- [ ] Verify the authentication requirements are accurately described
- [ ] Verify the overview information is accurate and complete

### For Each Endpoint

#### Get Site Info (`GET /api/1/energy_sites/{energy_site_id}/site_info`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Get Live Status (`GET /api/1/energy_sites/{energy_site_id}/live_status`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Get Energy History (`GET /api/1/energy_sites/{energy_site_id}/calendar_history`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify all query parameters are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Get Backup History (`GET /api/1/energy_sites/{energy_site_id}/calendar_history`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify all query parameters are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Get Charge History (`GET /api/1/energy_sites/{energy_site_id}/telemetry_history`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify all query parameters are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Set Backup Reserve (`POST /api/1/energy_sites/{energy_site_id}/backup`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the request body format is correct
- [ ] Verify all request body fields are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Set Grid Import/Export (`POST /api/1/energy_sites/{energy_site_id}/grid_import_export`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the request body format is correct
- [ ] Verify all request body fields are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Set Off-Grid Vehicle Charging Reserve (`POST /api/1/energy_sites/{energy_site_id}/off_grid_vehicle_charging_reserve`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the request body format is correct
- [ ] Verify all request body fields are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Set Operation Mode (`POST /api/1/energy_sites/{energy_site_id}/operation`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the request body format is correct
- [ ] Verify all request body fields are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

#### Set Storm Mode (`POST /api/1/energy_sites/{energy_site_id}/storm_mode`)

- [ ] Verify the endpoint path is correct
- [ ] Verify all path parameters are documented correctly
- [ ] Verify the request body format is correct
- [ ] Verify all request body fields are documented correctly
- [ ] Verify the response format matches the official documentation
- [ ] Verify all response fields are documented correctly
- [ ] Verify any optional parameters or headers are documented

### Data Models

- [ ] Verify all data models are documented correctly
- [ ] Verify all fields in each data model are documented correctly
- [ ] Verify the field types are correct
- [ ] Verify any constraints on field values are documented

### Enums

- [ ] Verify all enums are documented correctly
- [ ] Verify all enum values are documented correctly
- [ ] Verify the descriptions of enum values are accurate

## Documenting Discrepancies

For any discrepancies found, document the following:

1. The specific endpoint, parameter, or field with the discrepancy
2. What our documentation currently states
3. What the official documentation states
4. The recommended correction

## Updating Documentation

After completing the verification, update our documentation to correct any discrepancies found. Ensure that:

1. All corrections are made accurately
2. The documentation format remains consistent
3. Any new information is integrated seamlessly into the existing documentation

## Verification Frequency

It is recommended to perform this verification:

1. Whenever Tesla releases updates to their API
2. At least quarterly to ensure ongoing accuracy
3. Before any major release of software that depends on this documentation

## Notes on Tesla API Versioning

Be aware that Tesla may update their API without explicit version changes. Look for any indications in the official documentation about:

1. Recent changes to endpoints
2. Deprecated endpoints or parameters
3. New endpoints or parameters
4. Changes to data formats or structures

Document any such changes as part of the verification process.