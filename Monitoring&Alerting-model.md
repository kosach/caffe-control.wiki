**Monitoring table**

***
|№| Metric | Description| Dimensions| Infrastructure Resourse| Collection Method | Use Case|
|-|--------|------------|------------|----------------------|----------------------|---------|
|1.| CPU Usage| Percentage of CPU utilization across servers.|Server ID, Timestamp| Application Servers| System monitoring tools (e.g., Prometheus, Grafana).| Detect CPU bottlenecks and optimize resource allocation.|
|2.| Memory Usage| Amount of memory consumed by the application.| Server ID, Timestamp| Application Servers| Memory usage metrics from OS or monitoring tools.| Ensure memory resources are sufficient to prevent crashes.|
|3.| Disk I/O| Read/write operations on the server disk.| Disk ID, Server ID, Timestamp|Database Servers| OS monitoring tools or metrics collectors.| Monitor database performance and detect I/O bottlenecks.|
|4.| Network Latency|Time taken for data to travel between client and server.|Endpoint, Timestamp| Networking Equipment| Network monitoring tools (e.g., Ping, Traceroute).| Optimize network performance and detect potential delays.|
|5.| Database Query Response Time| Time taken by MongoDB Atlas to respond to queries.| Query Type, Timestamp| Database Servers| Database logs and query profiling tools in MongoDB Atlas.| Identify slow queries and optimize database performance.|
|6.| API Response Time| Average time taken for API endpoints to respond.| Endpoint, Timestamp| API Gateway, Application Servers| Monitoring tools (e.g., APM, New Relic, Datadog).| Identify and fix slow API endpoints to improve user experience.|
|7.| Error Rate| Percentage of failed transactions or API requests.| Error Type, Timestamp| Application Servers| Application logs and error tracking tools (e.g., Sentry, Bugsnag).|Detect and prioritize fixing errors impacting system reliability.|
|8.|Service Uptime|  Percentage of time the system is operational.| Service Name, Timestamp|All Infrastructure Components| Monitoring tools with uptime tracking (e.g., Pingdom).| Track reliability and availability of the application.|
|9.| Database Connection Count|Number of active connections to the database.|Timestamp|Database Servers|MongoDB Atlas monitoring or custom queries.|Ensure the database is not overloaded by too many connections.|
|10.| Data Synchronization Latency|Time taken to sync data between Google Sheets and MongoDB Atlas.|Timestamp|Application Servers, External Integrations|Custom monitoring using logs and integration timestamps.|Identify delays in synchronization and ensure real-time updates.|

**Alerting Table**

***

|№| Metric | Min/Max| Type| Criticality| Mitigation Plan| 
|-|--------|------------|------------|----------------------|----------------------|
|1.| CPU Usage| Min: N/A, Max: 85%| Threshold|High|Scale out to additional servers or optimize application processes causing high CPU usage.|
|2.| Memory Usage| Min: N/A, Max: 90%|Threshold|High|Restart memory-intensive processes, or increase server memory.|
|3.| Disk Space Utilization| Min: N/A, Max: 80%| Threshold|High| Clear old logs, expand disk space, or optimize database storage usage.|
|4.| Database Query Response Time|Max: 500ms| Threshold|High|Optimize database queries, add indexes, or scale database resources.|
|5.| API Response Time|Max: 400ms|Threshold|High|Identify slow endpoints via profiling and optimize API logic or scaling infrastructure.|
