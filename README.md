Cloud Services Comparative Study

A consolidated reference covering compute, serverless, databases, networking, containers, and monitoring across AWS, GCP, and Azure.

📌 1. Core Compute Services Comparison
Compute Overview

Traditional virtual machines offered by each cloud vendor:

Cloud	Service	Key Features	Instance Types	Pricing	Common Use Cases
AWS	EC2	Highly configurable, autoscaling, AMIs, deep ecosystem	General, Compute-Optimized, Memory-Optimized, GPU	On-Demand, Reserved, Spot	Web servers, batch jobs, enterprise apps
GCP	Compute Engine	Live-migration, sustained-use discounts, custom VM shapes	General, Compute-Optimized, Memory-Optimized, GPUs	On-Demand, Committed Use, Preemptible	ML workloads, custom VM sizing
Azure	Virtual Machines	Tight integration with enterprise tools	A-Series, D-Series, F-Series, GPU	Pay-As-You-Go, Reserved, Spot	Windows workloads, SAP, .NET apps
When to Choose What

AWS EC2: Best for largest ecosystem + global reach.

GCP Compute Engine: Best when you need custom VM shapes and ML-friendly infra.

Azure VMs: Best for Microsoft enterprise environments.



📌 2. Serverless Offerings Deep Dive
Platform Comparison
Cloud	Services	Event Model	Invocation	Languages	Cost Model
AWS	Lambda	Event-driven	API Gateway, S3 events, SNS, Cron	Node, Python, Java, Go, more	Pay per ms + requests
GCP	Cloud Functions / Cloud Run	HTTP + event triggers	Pub/Sub, Storage Events, Direct HTTP	Node, Python, Go, Java	Per request + compute time
Azure	Functions / Container Apps	Event-grid, HTTP	Timers, Queues, HTTP	C#, JS, Python, Java	Per execution + resources used
Conceptual Workflow Examples (No code)

Image Resizing Example (Concept Only)

AWS Lambda: S3 upload triggers Lambda → Lambda resizes image → stores back to S3.

GCP Cloud Functions: Cloud Storage upload triggers Function → Function processes image → stores in bucket.

Azure Functions: Blob Storage upload triggers Function → image processed → re-stored in blob container.

API Endpoint Example

Function/Cloud Run/Lambda receives HTTP request → validates → executes business logic → returns JSON.

📌 3. Managed Database Services
Relational Databases
Cloud	Service	Strengths	Weaknesses	Best For
AWS	RDS	Mature, multi-engine, automated ops	More expensive at scale	Traditional apps, enterprise workloads
GCP	Cloud SQL	Easy setup, strong security, MySQL/Postgres	Limited scale vs AWS	SaaS apps, transactional systems
Azure	Azure SQL	Deep Microsoft ecosystem integration	Heavily SQL-centric	Enterprise SQL Server apps
NoSQL Databases
Cloud	Service	Type	Strengths	Best Use Cases
AWS	DynamoDB	Key-Value	Massive scale, serverless, predictable latency	E-commerce, gaming, IoT
GCP	Firestore	Document	Realtime sync, serverless	Mobile apps, chat apps
GCP	Bigtable	Wide-Column	High throughput, petabyte scale	Time-series, ML
Azure	Cosmos DB	Multi-model	Global distribution, low latency	Global apps, multi-region workloads
Recommendations (By Need)

Transactional, relational → RDS / Cloud SQL / Azure SQL.

Document-based, flexible schemas → Firestore / Cosmos DB.

High-throughput analytics → Bigtable.

Extreme scalability + key-value → DynamoDB.



📌 4. Networking & Content Delivery
Core Networking Services
Cloud	VPC	DNS	CDN
AWS	VPC	Route 53	CloudFront
GCP	VPC	Cloud DNS	Cloud CDN
Azure	Virtual Network	Azure DNS	Azure CDN
High-Level Multi-Tier Architecture (Conceptual)
Internet → DNS → CDN → Load Balancer → App Tier in VPC/VNet → Database Tier (Private Subnet)

Security Groups / Firewalls Differences

AWS Security Groups: Stateful, attached to instances.

GCP Firewall Rules: Global or VPC-level, priority-based.

Azure NSGs: Applied to subnets or NICs.



📌 5. Container Orchestration & Management
Kubernetes Platforms
Cloud	Service	Type	Key Features	Management Overhead
AWS	EKS	Kubernetes	Deep AWS integration, scalable	Moderate (control plane managed)
AWS	ECS	Non-K8s	Simple, integrated with AWS	Low
GCP	GKE	Kubernetes	Best-in-class K8s automation, autopilot mode	Low
Azure	AKS	Kubernetes	Integrated with Azure AD & DevOps	Moderate
Container Registries
Cloud	Registry
AWS	ECR
GCP	Artifact Registry / Container Registry
Azure	ACR


📌 6. Monitoring and Logging
Platform Summary
Cloud	Monitoring	Logging	Additional Tools
AWS	CloudWatch	CloudWatch Logs	CloudTrail
GCP	Cloud Monitoring	Cloud Logging	Cloud Trace
Azure	Azure Monitor	Log Analytics	App Insights
Alerting Examples (Concept Only)

AWS CloudWatch: Set metric alarm for high error count → notify via SNS.

GCP Monitoring: Log-based alert triggers email/SMS when error logs spike.

Azure Monitor: Log Analytics query triggers alert rule → sends notification.
