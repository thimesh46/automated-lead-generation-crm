# Automated Lead Generation & CRM Pipeline

An automated workflow that collects business leads from Google Maps, processes and structures the data, and stores it in a Supabase database.

The project was originally developed to support website-service prospecting by automating the discovery and organisation of potential business clients.

## Overview

Finding potential clients manually through Google Maps can be repetitive and time-consuming.

This project automates that process by connecting web scraping, workflow orchestration, data processing and database storage into a single pipeline.

The initial implementation focuses on collecting restaurant business information in Colombo, Sri Lanka.

## Architecture

Google Maps → Apify → n8n → Data Processing → Supabase

### Workflow

1. **Manual Trigger** – Starts the automation.
2. **Apify Run Actor** – Executes a Google Maps scraping actor.
3. **Get Dataset Items** – Retrieves the scraped business records.
4. **JavaScript Code** – Processes and normalises the collected data.
5. **HTTP Request** – Sends structured lead records to the Supabase REST API.
6. **Supabase Database** – Stores the leads in the CRM database.

## Technology Stack

| Technology | Purpose |
|---|---|
| Google Maps | Business discovery and data source |
| Apify | Web scraping and data extraction |
| n8n | Workflow automation and orchestration |
| JavaScript | Data processing and normalisation |
| Supabase | Database and CRM data storage |
| PostgreSQL | Relational database |

## Data Collection

The workflow collects available business information, including:

- Business name
- Business category
- Address
- Neighbourhood
- City
- Postal code
- Country code
- Website
- Phone number
- Latitude and longitude
- Google Maps Place ID

The collected information is processed before being inserted into the database.

## Database Structure

The project uses a Supabase table named `leads`.

| Column | Description |
|---|---|
| id | Database-generated record identifier |
| business_name | Name of the business |
| category | Business category |
| address | Business address |
| neighborhood | Business neighbourhood |
| city | City |
| postal_code | Postal code |
| country_code | Country code |
| website | Business website |
| phone | Contact number |
| latitude | Geographic latitude |
| longitude | Geographic longitude |
| place_id | Google Maps Place ID |
| status | Lead status |
| source | Lead source |
| created_at | Record creation timestamp |

The database-generated `id` identifies each stored record. The Google Maps `place_id` provides a stable business identifier that can be used for duplicate detection.

## Current Features

- Automated Google Maps business data collection.
- Workflow orchestration using n8n.
- JavaScript-based data processing.
- Structured lead records.
- Automated database insertion through the Supabase REST API.
- Persistent lead storage in Supabase.

## Future Improvements

The current implementation is a functional first version. Potential improvements include:

- Stronger duplicate prevention and upsert handling.
- Website availability and quality checks.
- Lead enrichment.
- Automated lead qualification and scoring.
- Additional business categories and locations.
- Automated outreach integrations.
- Error handling and execution monitoring.
- A dedicated CRM dashboard.

## Learning Outcomes

This project provided practical experience with:

- Workflow automation and orchestration.
- REST API integration.
- HTTP requests and JSON data.
- Web scraping and data extraction.
- JavaScript data transformation.
- Relational database design.
- Supabase and PostgreSQL.
- Connecting multiple services into an automated pipeline.

## Project Status

**Status:** Basic implementation completed. Further improvements planned.

This is an ongoing learning project focused on developing practical software engineering and AI automation skills.

---

Built as part of my journey into software engineering, AI automation and entrepreneurship.
