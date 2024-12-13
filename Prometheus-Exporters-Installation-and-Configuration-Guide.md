<p><details>
<summary><strong>I. Node Exporter</strong></summary>
<br/>

* Node Exporter collects various metrics about the host machine, including CPU usage, memory usage, disk usage, network statistics, and more.
* It's used to monitor the host machines running the Docker containers.
* **Docker-compose config**
```yaml
node-exporter:
    image: quay.io/prometheus/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--collector.disable-defaults'
      - '--collector.diskstats'
      - '--collector.meminfo'
      - '--collector.cpu'
      - '--collector.filesystem'
      - '--log.level=debug'
```
* **configure Prometheus.yml**
```yaml
scrape_configs:
  - job_name: 'node_exporter'
    scrape_interval: 15s
    static_configs:
      - targets: ['<node_exporter_ip>:9090']
        labels:
          instance: 'node_exporter_instance_1' #default ip_address
```

<p><details>
<summary><strong>Sources for Monitoring NodeExporter Metrics</strong></summary>
<br/>

### Core Configuration Sources
- [Official GitHub repository: prometheus/node_exporter](https://github.com/prometheus/node_exporter)
- [MONITORING LINUX HOST METRICS WITH THE NODE EXPORTER](https://prometheus.io/docs/guides/node-exporter/)

### References for docker-compose config
- [StackOverflow node_exporter with different images](https://stackoverflow.com/questions/74490690/node-exporter-basic-auth-docker-compose)
- [Node Exporter, is it fine to run it inside a container?](https://groups.google.com/g/prometheus-users/c/ntQOBCVRTbA)

### Prometheus and Alerts
- [Host and hardware : node-exporter](https://samber.github.io/awesome-prometheus-alerts/rules.html#host-and-hardware)

### Grafana Dashboards
- [Node Exporter Grafana Dashboard 1860](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)

</details></p>   
</details></p>   
 
<p><details>
<summary><strong>II. cAdvisor</strong></summary>
<br/>

* cAdvisor (Container Advisor) provides container metrics, including CPU usage, memory usage, file system usage, network statistics, and more.
* It's used to monitor Docker containers in the setup.
* **Docker-compose config**
```yaml
cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - '8081:8080'
    privileged: true # Required on some systems for cAdvisor access
    volumes:
      - '/:/rootfs:ro'
      - '/var/run:/var/run:ro'
      - '/sys:/sys:ro'
      - '/var/lib/docker/:/var/lib/docker:ro'
    command:
      - '--log_cadvisor_usage'
      - '--logtostderr'
```


* **configure Prometheus.yml**
```yaml
scrape_configs:
  - job_name: 'cadvisor'
    scrape_interval: 15s
    static_configs:
      - targets: ['<cadvisor_ip>:9090']
        labels:
          instance: 'cadvisor_instance_1'
```
<p><details>
<summary><strong>Sources for Monitoring Cadvisor Metrics</strong></summary>
<br/>

### Core Configuration Sources
- [Official GitHub repository: google/cadvisor](https://github.com/google/cadvisor): An exporter for docker metrics, allowing you to collect various metrics from docker-container for monitoring purposes.

### Installation References
- [Docker Compose configuration](https://prometheus.io/docs/guides/cadvisor/#docker-compose-configuration)

### Prometheus and Alerts
- [PROMQL Alerts Cadvisor: Docker containers : google/cAdvisor ](https://samber.github.io/awesome-prometheus-alerts/rules.html#docker-containers)
</details></p>
</details></p>

<p><details>
<summary><strong>III.MySql Exporter</strong></summary>
<br/>

* A MySQL exporter for Prometheus, a monitoring system. This exporter collects MySQL server metrics and exposes them to Prometheus, enabling real-time monitoring and alerting based on the database performance and health.

<p><details>
<summary><strong>Configuration</strong></summary>
<br/>

* Create a MySQL user with the necessary permissions to gather metrics:
```sql
CREATE USER 'mysqld_exporter'@'<PrometheusHostIP>' IDENTIFIED BY 'StrongPassword' WITH MAX_USER_CONNECTIONS 2;
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'mysqld_exporter'@'<PrometheusHostIP>';
FLUSH PRIVILEGES;
EXIT
```

* Configure the Database Credentials **(my.cnf)**
```ini
[client]
user=mysqld_exporter
password=StrongPassword
host=192.168.246.83
port=3306
```
* **Configure docker-compose.yml**
```yaml
mysql-exporter:
    image: prom/mysqld-exporter:latest
    container_name: mysqld_exporter
    volumes:
      - ./mysql_exporter/my.cnf:/etc/my.cnf
    command:
      - "--config.my-cnf=/etc/my.cnf"
      - "--collect.global_status" #enabled by default
      - "--collect.global_variables" #enabled by default
      - "--collect.info_schema.innodb_metrics"
      - "--collect.info_schema.processlist" #Collect thread state counts from information_schema.processlist.
      #https://docs.percona.com/percona-server/5.7/diagnostics/process_list.html#example-output
      - "--collect.info_schema.query_response_time" #Collect query response time distribution if query_response_time_stats is ON.
      #https://docs.percona.com/percona-server/5.7/diagnostics/response_time_distribution.html
      - "--collect.info_schema.tables" #Collect metrics from information_schema.tables.
      #https://cratedb.com/docs/crate/reference/en/latest/general/information-schema.html
      - "--collect.info_schema.tablestats" #If running with userstat=1, set to true to collect table statistics.
      #https://docs.percona.com/percona-server/5.7/diagnostics/user_stats.html
      - "--collect.info_schema.schemastats"
      - "--collect.info_schema.userstats"
      - "--collect.perf_schema.eventsstatements"
      - "--collect.perf_schema.tablelocks"
      - "--collect.perf_schema.file_events"
      - "--collect.perf_schema.eventswaits"
      - "--collect.perf_schema.indexiowaits"
      - "--collect.perf_schema.tableiowaits"
      - "--web.listen-address=:9104"
      - "--web.telemetry-path=/metrics"
    ports:
      - "9104:9104"
    restart: unless-stopped
```

* **Configure prometheus.yml**
```yaml
scrape_configs:
  - job_name: 'mysql_exporter'
      scrape_interval: 15s
      static_configs:
        - targets: ['<mysql_exporter_IP>:9104']
          labels:
            instance: 'mysql_server_omicsdb'
```

</details></p>   

<p><details>
<summary><strong>Sources for Monitoring MySql Metrics</strong></summary>
<br/>

### Core Configuration Sources
- [Official GitHub repository: prometheus/mysqld_exporter](https://github.com/prometheus/mysqld_exporter): An exporter for MySql metrics, allowing you to collect various metrics from Mysql for monitoring purposes.

### Installation References
- [How to Setup Your MySQL Monitoring](https://help.scalegrid.io/docs/mysql-connecting-to-prometheus-and-grafana)
- [Deploying MySQL Containers](https://severalnines.com/blog/how-monitor-mysql-containers-prometheus-deployment-standalone-and-swarm-part-one/)

### Prometheus and Alerts
- [PROMQL Alerts MYSQL : prometheus/mysqld_exporter](https://samber.github.io/awesome-prometheus-alerts/rules#mysql): A collection of Prometheus alert rules specific to MySql metrics, utilizing prometheus/mysqld_exporter.

### Grafana Dashboards
 A Grafana dashboard designed for monitoring MySql, providing visualization of various metrics for better insights into your MySql deployments.
- [MySql Grafana DashBoard -14057](https://grafana.com/grafana/dashboards/14057-mysql/)
- [MySql Grafana DashBoard -7362](https://grafana.com/grafana/dashboards/7362-mysql-overview/)
- [MySql Grafana DashBoard -14031](https://grafana.com/grafana/dashboards/14031-mysql-dashboard/)
</details></p>
</details></p>
  
<p><details>
<summary><strong>IV. MongoDB Exporter</strong></summary>
<br/>

* MongoDB Exporter collects metrics from MongoDB databases, including database server status, replication information, and operation statistics.

<p><details>
<summary><strong>Configuration</strong></summary>
<br/>

* To set up a user for the MongoDB exporter with the necessary roles, follow these steps:

1. **Switch to the `admin` database**:

    ```javascript
    use admin
    ```

2. **Create a user with the `clusterMonitor` role and read access to a specific database (e.g., `yourDatabase`)**:

    ```javascript
    db.createUser({
      user: "exporterUser",
      pwd: "yourSecurePassword",
      roles: [
        { role: "clusterMonitor", db: "admin" },
        { role: "read", db: "yourDatabase" }
      ]
    });
    ```

* **Configure docker-compose.yml**
```yaml
 mongodb-exporter:
    image: percona/mongodb_exporter:0.20
    container_name: mongodb-exporter
    ports:
      - "9216:9216"
    command:
      - --mongodb.uri=mongodb://${MONGODB_USERNAME}:${MONGODB_PASSWORD}@${MONGODB_IP}:27017
      # - --compatible-mode #Enable old mongodb-exporter compatible metrics
      - --enable.dbstats #Enable collecting metrics from dbStats
      - --enable.top #Enable collecting metrics from top admin
      # - "--discovering-mode"
      - "--log.level=debug"
      # - --mongodb.indexstats-colls=omsdb.testRequest
      # - --mongodb.collstats-colls=db1.col1,db2.col2 #List of comma separared databases.collections to get $collStats                 
      # - --mongodb.global-conn-pool #Use global connection pool instead of creating new pool for each http request.
      # - --mongodb.direct-connect #Whether or not a direct connect should be made. Direct connections are not valid if multiple hosts are specified or an SRV URI is used
```
  _Note: In above give the `user` and `password` to access the mongodb. And the `host`&`port` on which the mongodb is running. For ex: `host`:`192.168.222.43`  `port`:`27017`_

* **Configure prometheus.yml**
```yaml
scrape_configs:
  - job_name: 'mongodb_exporter'
      scrape_interval: 15s
      static_configs:
        - targets: ['<mongodb-exporter_ip>:9216'] 
          labels:
            instance: 'mongodb_instance_1' #default ip_address
```
  _Note: Here in target give the `host` and `port` on which the mongodb-expoter is running_
 </details></p>

<p><details>
<summary><strong>Sources for Monitoring MongoDB Metrics</strong></summary>
<br/>

### Tools and Exporters
- [Official GitHub repository: percona/mongodb_exporter](https://github.com/percona/mongodb_exporter): An exporter for MongoDB metrics, allowing you to collect various metrics from MongoDB for monitoring purposes.

### MongoDB Metrics Guide
- [What MongoDB Metrics to Monitor](https://www.mongodb.com/resources/products/capabilities/how-to-monitor-mongodb-and-what-metrics-to-monitor): A resource by MongoDB providing insights into the key metrics to monitor when working with MongoDB databases.

### Detailed Monitoring Guides
- [A Detailed Guide to Key Metrics of MongoDB Monitoring](https://opstree.com/blog/2022/08/23/a-detailed-guide-to-key-metrics-of-mongodb-monitoring/): A comprehensive guide by Opstree covering key metrics for MongoDB monitoring and how to effectively monitor them.

### Prometheus and Alerts
- [PROMQL Alerts MongoDB : percona/mongodb_exporter](https://samber.github.io/awesome-prometheus-alerts/rules.html#mongodb): A collection of Prometheus alert rules specific to MongoDB metrics, utilizing percona/mongodb_exporter.

### Grafana Dashboards
- [Mongodb Grafana DashBoard](https://grafana.com/grafana/dashboards/16490-opstree-mongodb-dashboard/): A Grafana dashboard designed for monitoring MongoDB, providing visualization of various metrics for better insights into your MongoDB deployments.
</details></p>
</details></p>

<p><details>
<summary><strong>V. Redis Exporter</strong></summary>
<br/>

* Redis Exporter collects metrics from Redis servers, including server statistics, memory usage, client connections, and more.
* It's used to monitor Redis server instances.
* **Docker compose configuration**
```yaml
redis-exporter:
    image: quay.io/oliver006/redis_exporter
    container_name: redis-exporter
    ports:
      - "9121:9121"
    environment:
      - REDIS_ADDR=redis://$REDIS_IP:6379
```  

* **configure `prometheus.yml`**
```yaml
scrape_configs:
  - job_name: 'redis_exporter'
    scrape_interval: 15s
    static_configs:
      - targets: ['<redis_exporter_ip>:9090']
        labels:
          instance: 'redis_instance_1' #default ip_address
```

<p><details>
<summary><strong>Sources for Monitoring Redis Exporter Metrics</strong></summary>
<br/>

### Core Configuration Sources
- [Official GitHub repository: oliver006/redis_exporter](https://github.com/oliver006/redis_exporter)

### Installation References
- [Docker-compose for Redis monitoring and metrics](https://github.com/deanwilson/docker-compose-prometheus/blob/main/redis-server/README.md)
- [local Installation Overview](https://grafana.com/oss/prometheus/exporters/redis-exporter/)

### Prometheus and Alerts
- [PROMQL Alerts for Redis Exporter](https://samber.github.io/awesome-prometheus-alerts/rules.html#redis)

### Grafana Dashboards
- [Redis Exporter Quickstart and Dashboard - 14091](https://grafana.com/grafana/dashboards/14091-redis-dashboard-for-prometheus-redis-exporter-1-x/)  
</details></p>
</details></p>

<p><details>
<summary><strong>VI. JMX Exporter</strong></summary>
<br/>

- With JMX Exporter, you can instrument your Java application to collect various metrics like memory usage, garbage collection statistics, thread counts, and custom application-specific metrics

- JMX: Java applications have a built-in monitoring system called JMX. JMX exposes various metrics about the application's health, like memory usage, thread count, and garbage collection activity.

- Connects to JMX: It establishes a connection with the JMX interface of a running Java application.
- Collects metrics: It gathers various metrics exposed by the application through JMX, such as:
  - JVM memory usage
  - Thread pool activity
  - Garbage collection statistics
  - Custom application metrics exposed through MBeans
  - Converts to Prometheus format: It converts the collected metrics into a format that 
  - Prometheus can understand, which is a time series format with labels.
- Exposes metrics via HTTP: It runs as a Java agent or standalone server and exposes the converted metrics through an HTTP endpoint.


