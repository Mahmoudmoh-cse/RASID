# RASID

AI-Powered Coastal Erosion Intelligence for Egypt

## Team

- Shrouq Waleed
- Mahmoud Mohamed
- Youssef Adel
- Yassin Nasra

## Theme

RASID uses AI, satellite imagery, and predictive analytics to monitor coastal erosion, identify high-risk zones, and support proactive climate resilience and coastal protection.

## Problem Statement

Egypt's coastal cities are facing a rapidly growing erosion and sea-level rise crisis, especially along the Mediterranean coast. Shorelines are shrinking, infrastructure is collapsing, and governments often respond only after disasters occur rather than preventing them early.

We want to become proactive rather than reactive.

Communities living in Alexandria, Kafr El-Sheikh, El Alamein, and other coastal regions are directly affected. Residents, businesses, tourism developers, engineers, environmental organizations, and government agencies all suffer from increasing risks to homes, roads, beaches, and investments.

The problem persists because coastal monitoring is still fragmented, slow, and largely reactive. Existing approaches depend heavily on manual observation, delayed reports, and limited forecasting capabilities. Decision-makers often lack real-time data and predictive insights needed for early intervention.

## Severity

- Egypt is ranked the 5th most vulnerable country to sea-level rise.
- Around 0.46 km² of coastline is lost every year.
- Kafr El-Sheikh's coastline has receded by nearly 840 meters since 1990.
- More than 280 buildings have collapsed in Alexandria due to coastal impacts.
- Approximately 7,000 buildings are currently at risk.
- By 2100, nearly 84 million people could be affected, with over 21 million facing displacement.

## Solution

RASID is an AI-powered coastal intelligence platform that uses satellite imagery and predictive analytics to detect erosion risks early and help governments shift from reactive disaster response to proactive coastal protection.

RASID addresses this challenge by using satellite imagery, AI, and predictive analytics to continuously monitor coastal changes, detect erosion patterns early, and help authorities shift from reactive crisis response to proactive coastal protection.

## Key User Journey

1. Satellite imagery and shoreline data are continuously collected and analyzed every few days using AI and machine learning models.
2. RASID detects erosion patterns, identifies high-risk coastal zones, and predicts future threats over the next 5-10 years.
3. Government agencies, engineers, and urban planners access a real-time dashboard with risk maps, alerts, and prioritized engineering recommendations.
4. Decision-makers take preventive actions before infrastructure collapses, land loss, or displacement occur.

## What Makes RASID Novel

Unlike traditional coastal monitoring systems that rely on delayed reports and manual observation, RASID combines real-time satellite monitoring, machine learning prediction, and actionable engineering insights in one unified platform. The solution is designed specifically for Egypt's coastal challenges and focuses on prevention rather than reaction.

The team already developed a functional prototype dashboard, integrated CoastSat to extract real shoreline data, and successfully collected coastal data from Sidi Abdel Rahman as the first case study. This provides a strong technical foundation and real-world validation to scale across Egypt and eventually the MENA region.

## Frontend

- Interactive web dashboard for real-time coastal monitoring.
- Displays shoreline maps, erosion hotspots, risk levels, and predictive analytics.
- User-friendly interface for governments, engineers, and researchers.

## Backend / API

- Python-based FastAPI backend for data processing and AI integration.
- CoastSat integration to extract shoreline data from satellite imagery.
- APIs for satellite updates, risk analysis, predictions, and dashboard communication.

## AI Models / Data

- Uses Sentinel-2 satellite imagery and CoastSat datasets.
- Machine learning models analyze shoreline movement and erosion patterns.
- Predictive AI forecasts high-risk coastal zones over the next 5-10 years.
- Risk scoring system prioritizes areas requiring urgent intervention.

## Infrastructure & Deployment

- Cloud-based deployment for scalability and continuous monitoring.
- Automated satellite data collection every few days.
- Centralized database stores historical shoreline and risk data.
- Designed to scale across Egypt's coastline and later the MENA region.

## System Flow

1. Satellite Imagery
2. CoastSat Processing
3. ML Erosion Detection
4. Risk Prediction Engine
5. Dashboard & Alerts
6. Decision Makers

## Key Trade-Offs

- Focused first on accurate shoreline monitoring before expanding forecasting features.
- Used open-source satellite tools to reduce costs and improve accessibility.
- Prioritized real-time usability and practical decision support over overly complex infrastructure.
- Built an MVP prototype first to validate the concept quickly using real coastal data from Sidi Abdel Rahman.

## Repository Structure

```text
Rasid/
├── backend/              # FastAPI services, AI integration, and data APIs
├── frontend/             # Interactive coastal monitoring dashboard
├── data/                 # Sample or processed data placeholders
├── docs/                 # Architecture, research, and planning documents
├── README.md
└── .gitignore
```

## Architecture

The detailed architecture will be added later in [`docs/architecture.md`](docs/architecture.md).

