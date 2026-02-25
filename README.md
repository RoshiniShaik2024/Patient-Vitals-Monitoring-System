# Patient Vitals Monitoring System – Google Cloud Platform

## Overview
The Patient Vitals Monitoring System is a scalable, event-driven healthcare monitoring platform built on Google Cloud Platform (GCP). The system enables real-time ingestion, processing, storage, and visualization of patient vital signs to support continuous monitoring and early detection of abnormal conditions.

This project demonstrates applied cloud architecture, real-time data engineering, and healthcare-focused system design principles.

---

## Architecture

### Data Flow

1. Simulated patient devices generate vital signs data:
   - Heart Rate
   - Blood Pressure
   - SpO2
   - Temperature

2. Data is streamed into **Google Cloud Pub/Sub** for real-time ingestion.

3. Event-driven processing is handled using:
   - **Cloud Functions** or
   - **Cloud Run**

4. Processed data is stored in:
   - **BigQuery** (structured analytical storage)
   - **Cloud Storage** (raw data archival)

5. Data is visualized through **Looker Studio** dashboards.

6. Threshold-based logic triggers alerts when abnormal readings are detected.

---

## Key Features

- Real-time streaming data pipeline
- Serverless event-driven processing
- Automated abnormal vitals detection
- Scalable cloud-native architecture
- Secure role-based access control
- Interactive analytics dashboards

---

## Technology Stack

- Google Cloud Pub/Sub  
- Cloud Functions / Cloud Run  
- BigQuery  
- Cloud Storage  
- Looker Studio  
- Identity & Access Management (IAM)  
- Encryption (Data at Rest & In Transit)

---

## Security & Compliance Considerations

- Role-Based Access Control (RBAC) via IAM
- Data encryption at rest and in transit
- Separation of raw and processed datasets
- Designed following healthcare data protection best practices

---

## Skills Demonstrated

- Cloud Data Engineering
- Real-Time Streaming Architecture
- Serverless Computing
- Healthcare Data Systems
- BigQuery Analytics
- Secure Data Pipelines
- Dashboard Development

---

## Future Enhancements

- Integration with Vertex AI for anomaly detection
- SMS/Email alert notifications
- FHIR-based interoperability support
- Multi-patient monitoring dashboard