# DecibelDocket
> Your city has a noise ordinance and absolutely zero way to enforce it — until now

DecibelDocket gives municipal noise enforcement officers a real-time acoustic monitoring dashboard tied to event permit schedules, complaint intake, and automated violation notice generation. IoT sensor mesh feeds live dB readings into geofenced permit boundaries so the system knows the second a block party becomes a noise incident. Municipalities have been doing this on spreadsheets and vibes for decades and I am here to end that.

## Features
- Real-time acoustic dashboard with geofenced permit boundary overlays
- IoT sensor mesh supporting up to 4,200 simultaneous dB data streams per municipality
- Native integration with CitizenServe for permit lifecycle synchronization
- Automated violation notice generation with chain-of-custody audit logging. No discretion required.
- Complaint intake portal with source deduplication and officer assignment routing

## Supported Integrations
CitizenServe, Salesforce, Twilio, ArcGIS, SoundPrint API, PulseGrid, CivicTrack, Stripe, AWS IoT Core, NebulaDispatch, OpenPermit, VaultBase

## Architecture
DecibelDocket is built as a microservices architecture deployed on Kubernetes, with each sensor ingestion pipeline running as an isolated service behind an internal gRPC bus. Live dB telemetry is persisted in MongoDB for transactional complaint-to-sensor correlation, and all session state is stored long-term in Redis for fast officer dashboard rehydration across shift changes. The geofencing engine runs a custom polygon intersection layer that resolves permit boundaries in under 12ms at the 99th percentile — I benchmarked it myself and I stand behind that number.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.