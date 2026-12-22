# Employee Service Portal & Request Management

A ServiceNow portfolio project developed for **DSnow Solutions** to streamline employee equipment requests through Employee Center, Service Catalog, and automated request fulfillment.

## Project Overview

This project demonstrates how employees can submit equipment requests through an Employee Center portal and how those requests can be processed using ServiceNow catalog configurations and Flow Designer automation.

The solution includes catalog client-side validation, employee information retrieval using GlideAjax, data imports using Import Sets, and conditional fulfillment routing using Decision Tables.

## Objectives

- Provide an employee-facing portal for equipment requests.
- Configure a Service Catalog item with appropriate variables and validation.
- Import employee and equipment data using Import Sets and Transform Maps.
- Automate request fulfillment using Flow Designer and Subflows.
- Route requests based on equipment type and requested quantity.
- Retrieve employee department information using Script Includes and GlideAjax.
- Apply role-based access to the employee information retrieval functionality.

## Features Implemented

### 1. Employee Center
- Configured Employee Center (`esc`).
- Created the Technology Services → Hardware taxonomy structure.
- Added the equipment request catalog item under the Hardware topic.

### 2. Service Catalog
- Created the **Request IT Support Equipment** catalog item.
- Configured Equipment Type, Business Justification, Quantity, and Employee Department variables.
- Implemented a Catalog UI Policy to make Business Justification mandatory for laptop requests.
- Created Catalog Client Scripts for employee department population and quantity validation.
- Configured User Criteria to control catalog item availability.

### 3. Import Sets and Transform Maps
- Created an employee equipment CSV data source.
- Configured an Import Set staging table.
- Processed an import containing five sample records with zero errors.
- Created Transform Maps for the user and custom equipment import target tables.
- Configured field mappings for employee and equipment information.

*Note: The user-table Transform Map was configured but not executed as part of the final project testing.*

### 4. Flow Designer and Subflows
- Created the **DSnow - Equipment Request Fulfillment** flow.
- Configured catalog task creation for request assessment.
- Retrieved catalog variables and evaluated fulfillment conditions.
- Created a reusable fulfillment Subflow.
- Configured separate fulfillment paths for standard and bulk equipment requests.

### 5. Decision Tables
- Created the **DSnow - Equipment Request Decision** table.
- Configured decision conditions using Equipment Type and Quantity.
- Routed requests to Standard or Bulk Equipment Fulfillment categories.

### 6. Script Includes and GlideAjax
- Created the `DSnowEmployeeProfileAjax` Script Include.
- Enabled GlideAjax access.
- Retrieved the logged-in employee's department using a server-side GlideRecordSecure query.
- Populated the Employee Department catalog variable through a Catalog Client Script.

### 7. Access Control
- Created the `dsn_employee` role.
- Configured the Script Include access requirement.
- Assigned the role through the DSnow - IT Support group.

## Testing and Results

| Test | Result |
|---|---|
| Laptop justification validation | Passed |
| Non-laptop justification behaviour | Passed |
| Quantity validation (zero, negative, decimal, text) | Passed |
| Employee department auto-population for an authorized user | Passed |
| Import of five sample records | 5 inserted, 0 errors |
| Standard equipment fulfillment | Flow completed successfully |
| Bulk equipment fulfillment | Flow completed successfully |
| Role-based access behaviour | Tested |

**Fulfillment testing:**
- Standard request: Keyboard, quantity 1.
- Bulk request: Keyboard, quantity 2.

The bulk fulfillment task was intentionally left open because the project demonstrates task creation and routing, not actual equipment delivery.

## Technologies and ServiceNow Concepts

- ServiceNow Platform
- Employee Center
- Service Catalog
- Import Sets and Transform Maps
- Flow Designer and Subflows
- Decision Tables
- Catalog Client Scripts
- Catalog UI Policies
- JavaScript
- Script Includes
- GlideAjax
- GlideRecordSecure
- User Criteria
- Role-based Access Control

## Repository Structure

```text
Employee-Service-Portal-Request-Management/
├── README.md
├── screenshots/
│   ├── employee-center/
│   ├── service-catalog/
│   ├── import-sets/
│   ├── flow-designer/
│   ├── decision-tables/
│   ├── script-includes-glideajax/
│   └── access-control/
└── documentation/
    └── DSnow_Employee_Service_Portal_Request_Management_Report.pdf
```

## Documentation and Evidence

- **Project Report:** Available in the `documentation/` directory.
- **Implementation Screenshots:** Available in the `screenshots/` directory, organized by feature.

## Project Information

- **Project:** Employee Service Portal & Request Management
- **Organization:** DSnow Solutions (Fictional)
- **Platform:** ServiceNow Personal Developer Instance
- **Project Type:** ITSM / ServiceNow Administration and Development Portfolio Project

This project was developed in a personal learning environment. It is intended for demonstration and educational purposes and is not a production deployment.
