# Tesla Fleet API Documentation

This repository contains documentation for the Tesla Fleet API, including detailed endpoint documentation and an OpenAPI specification.

## Overview

The Tesla Fleet API allows you to interact with Tesla vehicles and energy products. This documentation was created by analyzing the Kotlin SDK implementation in this repository.

## Documentation Files

The documentation is organized into the following files:

1. **tesla-fleet-api-energy-endpoints.md**: Documentation for Energy endpoints
2. **tesla-fleet-api-vehicle-endpoints.md**: Documentation for Vehicle endpoints
3. **tesla-fleet-api-charging-endpoints.md**: Documentation for Charging endpoints
4. **tesla-fleet-api-user-endpoints.md**: Documentation for User endpoints
5. **tesla-fleet-api-oauth-endpoints.md**: Documentation for OAuth endpoints
6. **tesla-fleet-api-openapi.yaml**: OpenAPI specification for the Tesla Fleet API

## Using the Documentation

Each documentation file contains:

- An overview of the API domain
- Base URL information
- Authentication requirements
- Detailed endpoint documentation
- Request and response models
- Enums and other data structures

The documentation is designed to be read in Markdown format, but can also be converted to HTML or PDF for easier reading.

## Using the OpenAPI Specification

The OpenAPI specification (`tesla-fleet-api-openapi.yaml`) can be used with various tools:

1. **Documentation Generation**: Import the specification into tools like Swagger UI, ReDoc, or Stoplight to generate interactive API documentation.

2. **Code Generation**: Use tools like OpenAPI Generator to generate client libraries in various programming languages.

3. **API Testing**: Import the specification into tools like Postman or Insomnia to test the API endpoints.

4. **API Validation**: Use the specification to validate API requests and responses.

### Example: Viewing the Documentation with Swagger UI

1. Clone this repository
2. Install Swagger UI (or use the Docker image)
3. Point Swagger UI to the `tesla-fleet-api-openapi.yaml` file
4. Open Swagger UI in your browser

### Example: Generating a Client Library

1. Install OpenAPI Generator
2. Run the following command:
   ```
   openapi-generator generate -i tesla-fleet-api-openapi.yaml -g <language> -o <output-directory>
   ```
   Replace `<language>` with your desired language (e.g., `java`, `python`, `javascript`) and `<output-directory>` with the directory where you want the generated code to be placed.

## Limitations

This documentation is based on the analysis of the Kotlin SDK implementation and may not cover all aspects of the Tesla Fleet API. The OpenAPI specification includes only a subset of the endpoints and schemas to keep the file manageable.

## Official Documentation

For the official Tesla Fleet API documentation, visit:
https://developer.tesla.com/docs/fleet-api

## License

This documentation is provided for educational purposes only. The Tesla Fleet API is owned by Tesla, Inc. and is subject to their terms of use.

## Contributing

If you find any issues or have suggestions for improvements, please feel free to submit a pull request or open an issue.