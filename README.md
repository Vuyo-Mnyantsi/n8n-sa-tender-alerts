
SA Government Tenders – Daily 08:00 Alert (n8n)

An automated n8n workflow that fetches daily South African government tender releases, filters them for general supply and delivery opportunities across four target provinces, and sends a formatted HTML summary via email every morning at 08:00 SAST (Africa/Johannesburg).

Overview

• Schedule: Runs daily at 08:00 (Africa/Johannesburg).
• Data Source: National Treasury eTenders OCDS API (etenders.gov.za).
• Target Provinces: Gauteng (GP), Eastern Cape (EC), Western Cape (WC), and North West (NW).
• Target Categories: General supply, goods, equipment, stationery, cleaning materials, consumables, and delivery tenders (excluding specialized medical/clinical services, heavy civil engineering, IT software licensing, and security guarding).
• Delivery: Sends an HTML summary email via SMTP (skipping days with zero matching tenders).

Workflow Structure

1. Every Morning 08:00 (Johannesburg): Schedule trigger set to 08:00 SAST.
2. Workflow Configuration: Holds configurable parameters (such as target provinces and recipient email).
3. Fetch eTenders OCDS Releases: Queries the eTenders OCDS endpoint for newly published releases.
4. Filter Tenders (Supply/Goods/Delivery, 4 Provinces): JavaScript Code node that filters releases by province and scope keywords, while flagging compliance requirements (such as B-BBEE / CSD mentions).
5. IF / Format Daily Summary: Checks that at least one matching tender exists and builds a clean HTML email table.
6. Send an Email: Delivers the daily digest via SMTP.

Setup Instructions

1. Import the Workflow:
	• Open your n8n instance and create a new workflow.
	• Click the top-right menu (...) > Import from File and select sa-gov-tender-alert.json (or copy the JSON and paste it onto the canvas with Ctrl + V).
2. Configure Timezone:
	• Open Workflow Settings (... > Settings) and ensure Timezone is set to Africa/Johannesburg.
3. Set Up SMTP Credentials:
	• Open the Send an Email node and create a new SMTP credential (for Gmail, use host https://gmail.com, port 465, SSL/TLS enabled, and a Google App Password).
	• Update From Email and To Email with your address.
4. Test & Publish:
	• Click Execute Workflow to verify data retrieval and email delivery.
	• Click Publish (toggle Active ON) to enable the 08:00 AM daily schedule.
