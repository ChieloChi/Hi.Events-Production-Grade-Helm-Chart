# Hi.Events-Production-Grade-Helm-Chart
**🔗 Project Location**
The repository and Helm chart are hosted publicly on Evocloud: 👉 View the Repository on Evocloud https://github.com/evocloud-dev/evocloud-saas/tree/main/hievents-helm-chart

**Project Overview**
This project showcases a production-grade, highly-configurable Helm Chart developed to package, deploy, and scale the Hi.Events platform (a modern Laravel/SaaS event management application) on Kubernetes.

The chart automates the provisioning of the multi-tier SaaS stack, database dependencies, routing logic, and autoscaling configurations, ensuring a zero-downtime deployment.

**Key Components Packaged in the Chart**
The Helm chart automates the deployment of the entire application layer:

- Web Routing Proxy (Nginx): An ingress routing layer handling rewrites for /api, /storage endpoints, and a security reject handler for /sw.js service worker bypasses.
- Frontend Service: A server-side rendered (SSR) client interface.
- Backend API: A Laravel-based application API.
- Queue Worker: A dedicated pod running background worker threads (php artisan queue:work).
- Scheduler: A Kubernetes CronJob running every minute to trigger scheduled tasks (php artisan schedule:run).
- Init & Migration Jobs: A run-once Kubernetes Job that executes database schema updates (php artisan migrate) and clears application cache.
- Databases (PostgreSQL & Valkey/Redis): StatefulSets with persistent volumes and headless services.
  
**Architecture & Features**
1. Robust Service Separation & Scaling
- Splits the application into stateless micro-services (Nginx router, frontend, backend API, worker) and stateful databases.
- Implements Pod Disruption Budgets (PDB) for the backend and frontend to ensure high availability during cluster upgrades.
- Configures Horizontal Pod Autoscaling (HPA) for the backend and frontend based on CPU utilization metrics.
2. Startup Sequencing & Health Checks
- Implements wait-for-database init containers using pg_isready and redis-cli ping to guarantee the backend and migration jobs only start when dependencies are ready.
- Configures TCP and HTTP startup, liveness, and readiness probes on the web services to prevent routing traffic to unhealthy pods.
3. Dynamic Environmental Variables & Secret Management
- Centralized Laravel config map mapping database connection parameters, cache drivers, S3/minio storage backends, and app URLs.
- Secure Kubernetes secret orchestration for JWT tokens, application encryption keys, and database passwords.
4. Storage Persistent Disks
- Mounts high-performance PersistentVolumeClaim disks for local storage drivers to persist uploaded assets (PDFs, images) across pod restarts.
- Configures postStart lifecycle hooks on backend containers to symlink storage directories automatically.
