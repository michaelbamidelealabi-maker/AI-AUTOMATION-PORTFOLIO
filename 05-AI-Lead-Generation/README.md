Project 5: AI Lead Generation Workflow

Project Overview

This project is an automated lead generation workflow built with n8n as part of an international AI Automation training programme.

The workflow retrieves business information from the Wispra Public API, filters and validates the data, stores qualified business records in Google Sheets, and sends a Telegram notification when the automation is complete.

The project demonstrates how API integration and workflow automation can simplify business data collection and lead management.

Project Objectives

- Automate business data collection using a public API.
- Filter business records based on selected geographical locations.
- Clean and organize retrieved information.
- Validate important business fields before storage.
- Build a structured lead database in Google Sheets.
- Receive automated completion notifications through Telegram.

Workflow Architecture

The automation consists of the following n8n nodes:

1. Manual Trigger: Starts the workflow whenever the automation is run.
2. HTTP Request: Connects to the Wispra Public API and retrieves business information in JSON format.
3. Code: Cleans and filters the retrieved data, retaining businesses located in European countries, the United States, and Canada.
4. Set: Selects and organizes the required business fields:
   - Business Name
   - Website
   - Category
   - City
   - Country
   - Description
   - Slug
   - Business ID
5. IF: Validates the records by checking that essential fields, including business name and website, are not empty.
6. Google Sheets – Append Row: Saves valid business records into a structured spreadsheet.
7. Telegram: Sends a notification confirming workflow completion.

Technologies Used

- n8n – Workflow automation
- Wispra Public API – Business data retrieval
- HTTP Request – API integration
- JavaScript – Data cleaning and filtering
- Google Sheets – Lead storage
- Telegram – Automated notifications

Testing and Results

The workflow was executed successfully, and all configured steps worked as expected.

Testing confirmed that:

- Business information was retrieved from the public API.
- Records were filtered according to the selected geographical criteria.
- Required business fields were selected and organized.
- Records with missing business names or websites were prevented from proceeding through the valid-data route.
- Valid records were added to Google Sheets.
- Telegram sent a completion notification.

Project Outcome

The project successfully demonstrated an automated process for collecting, filtering, validating, and storing business information.

It provided practical experience in API integration, JavaScript-based data processing, conditional validation, spreadsheet automation, and notification systems.

The workflow was relatively quick to build, taking less than 20 minutes, while providing a practical demonstration of how n8n can support business lead generation.

Future Improvements

- Introduce more advanced lead qualification criteria.
- Add duplicate detection to prevent repeated business records.
- Integrate AI-powered lead scoring.
- Add automated email outreach capabilities.
- Expand reporting and lead analysis.

Project Evidence

Screenshots of the n8n workflow and its configuration are available in the "screenshots" folder.

Project Status

Completed and successfully tested.
