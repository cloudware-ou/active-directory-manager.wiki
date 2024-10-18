# Release Notes: Version 1.0.0 – October 2024

## New Features
- **Command adding to database:** Introduced a REST API endpoint to send a command to Active Directory.
- **Create script for executing Active Directory commands:** Added powershall script to retrive and execute commands from database in Active Directory.

## Bug Fixes
- **Database listening:** Fixed an issue where script was not listening database changes. ([#58](../issues/58))
- **Docker Setup:** Powershell script is running in Docker container to avoid errors during set up. ([#25](../issues/25))

## Known Issues
- **Swagger UI Configuration:** The Swagger UI for API documentation has limited interactivity and requires further configuration for enhanced user experience. Expected fix in Iteration 3. ([#53](../issues/53))
