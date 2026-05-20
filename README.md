# EspalierOS
> finally, boutique winery trellis management that doesn't run on a whiteboard and vibes

EspalierOS is the operational backbone your fruit wall system has always needed and never had. It tracks every vine wire, cordon arm, and spur position across your entire property, then generates pruning schedules so precise your vineyard manager will think you hired a consultant. This is the ops layer that Napa forgot to build, and it's going to be enormous.

## Features
- Full fruit wall mapping with per-vine wire tension state and cordon arm position tracking
- Canopy vigor scoring across 14 distinct varietal training profiles with automatic spur load balancing
- Frost calendar integration that actually accounts for your specific valley floor microclimate
- Auto-generated pruning windows synced to real-time degree-day accumulation — no more guessing like your grandfather did
- Soil moisture sensor ingestion with threshold alerting per block, not per property

## Supported Integrations
Winefield360, Davis Instruments WeatherLink, Trellis&Co API, VitiSync Pro, CropManage, Pessl Instruments METOS, AgriWebb, SoilScout, Onset HOBO, DegreeDay.net, Salesforce Agribusiness Cloud, VineMapper SaaS

## Architecture

EspalierOS is built as a set of loosely coupled microservices — an ingestion layer, a scheduling engine, and a mapping renderer — all coordinated through a RabbitMQ event bus. Vine state and positional data live in MongoDB because the schema flexibility matches the chaos of real vineyard data. The degree-day cache and sensor polling queues run on Redis, which handles the long-term accumulation history across full growing seasons without breaking a sweat. Every service ships in a Docker container and the whole thing orchestrates on a single beefy VPS because Kubernetes is a solution to a problem I don't have yet.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.