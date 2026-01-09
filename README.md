# Modern-Real-Time-Data-Engineering-with-Microsoft-Fabric
### Streaming, transforming, and visualizing real-time weather data using Microsoft Fabric Event Streaming, Eventhouse (KQL), and Power BI.

This project is an end-to-end real-time data engineering case study where I demonstrated how live weather data can be ingested, transformed, and modeled using Microsoft Fabric’s modern streaming architecture.

I used the fabric real-time intelligence feature to continuously ingest weather data as JSON events, processed in Eventhouse using KQL (Kusto Query Language), and transformed into clean, analytics-ready tables.
The project focuses on data engineering best practices and it highlights how Microsoft Fabric can be used to build scalable, production-style streaming pipelines from ingestion to consumption.


## Tech Stack Used
| **Layer**                      | **Tools & Technologies**                                                 |
| ------------------------------ | --------------------------------------------------------------           |
| **Data Source**                | WeatherAPI (External REST API)                                           |
| **Data Ingestion & Streaming** | Microsoft Fabric notebook, Event Streaming, Event Hub (Fabric-managed)   |
| **Compute & Processing**       | Eventhouse (KQL Database), Kusto Query Language (KQL)                    |
| **Data Transformation**        | KQL Functions (`parse_json`, `mv-expand`, `extend`, `project`)           |
| **Storage**                    | Eventhouse Tables (Real-time analytics storage)                          |
| **Analytics & Visualization**  | Power BI ( Real-time Dashboard)                                          |
| **Orchestration**              | Fabric Eventstream Triggers                                              |


## Architecture
<img width="1920" height="1080" alt="data engineering project workflow" src="https://github.com/user-attachments/assets/0da8b6e9-c898-4569-af33-a4b08172eca0" />

# Solution Overview
For a detailed explanation of the solution design, architecture decisions, data modeling approach, and step-by-step walkthrough, please read my article published on LinkedIn.
👉 Link to the LinkedIn article: (https://www.linkedin.com/pulse/modern-real-time-data-engineering-microsoft-fabric-weather-sobalaje-lldqe)

