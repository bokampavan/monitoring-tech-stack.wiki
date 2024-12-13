Welcome to the monitoring-tech-stack wiki!
# **<span dir="">Documenting Installation of Monitoring Stack</span>**

### **Monitoring Setup Overview:**

The monitoring setup includes several components to collect metrics from different services and systems, store them, and visualize them for analysis. The key components include:

<details>
<summary><strong>Directory Structure for Monitoring Setup</strong></summary>

```
monitoring/
  ├── alertmanager/
  │   └── alertmanager.yml
  ├── docker-compose.yml
  ├── grafana/
  │   ├── config.monitoring
  │   └── provisioning/
  │       └── datasources/
  │           └── prometheus_ds.yml
  ├── mysql_exporter/
  │   └── my.cnf
  ├── prometheus/
  │   ├── prometheus.yml
  │   └── rules/
  │       ├── docker_rules.yml
  │       ├── mongodb_exporter_rules.yml
  │       ├── mysql_rules.yml
  │       ├── node_exporter_rules.yml
  │       └── redis_exporter_rules.yml
```
</details>

<p><details>
<summary><strong>I. Prometheus</strong></summary>
<br/>

* Prometheus is a leading open-source monitoring and alerting toolkit designed for reliability and scalability. It collects metrics from monitored targets by scraping metrics HTTP endpoints on these targets.
* In the provided setup, Prometheus is configured to scrape metrics from various exporters, such as cAdvisor, Node Exporter, Blackbox Exporter, MongoDB Exporter, and Redis Exporter.
* **Docker-compose config**
```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=1y'
      - '--storage.tsdb.retention.size=1GB'
      - '--web.enable-lifecycle'
      - '--log.level=debug'
      - '--enable-feature=auto-gomemlimit' # Enable auto GOMEMLIMIT
      - '--auto-gomemlimit.ratio=0.9' # Set the memory ratio
```
* **Configuration prometheus.yml**
```yaml
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  scrape_timeout: 15s #How long until a scrape request times out
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).
  query_log_file: /prometheus/query.log #File to which PromQL queries are logged.
# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
           - <alertmanager_ip>:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  - "/etc/prometheus/node_exporter_rules.yml"
  
# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['<prometheus_ip>:9090']
        labels:
          instance: 'prometheus_instance_1' #default ip_address
```
<details>
<summary><strong>Sources for Prometheus</strong></summary>

### Core Configuration Sources
- [Prometheus Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [docker-compose prometheus --feature flags](https://prometheus.io/docs/prometheus/latest/feature_flags/#auto-gomaxprocs)
- [Types of Prometheus Metrics](https://www.timescale.com/blog/four-types-prometheus-metrics-to-collect/#:~:text=The%20four%20types%20of%20metrics,endpoints%20that%20expose%20these%20metrics.)
- [PROMQL Cheat Sheet](https://promlabs.com/promql-cheat-sheet/)

### Prometheus and Alerts
- [Prometheus self-monitoring Alerts](https://samber.github.io/awesome-prometheus-alerts/rules.html#prometheus-self-monitoring)
</details></p>
</details></p>
   
<p><details>
<summary><strong>II. Grafana</strong></summary>
<br/>

   * Grafana is a leading open-source platform for monitoring and observability. It provides visualization and analytics tools to create dashboards for monitoring metrics.
   * In the provided setup, Grafana is used as the dashboarding and visualization tool to display the metrics collected by Prometheus.
   * **Docker-compose config**
```yaml
grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning/:/etc/grafana/provisioning/
      - ./grafana/provisioning/datasources:/etc/grafana/provisioning/datasources
    env_file:
      - ./grafana/config.monitoring
```

<p><details>
<summary><strong>Grafana Volumes Configuration</strong></summary>
<br/>

> **Note:** The following volume mappings are used for configuring Grafana in the Docker Compose setup. These mappings ensure persistent data storage and proper configuration provisioning. However, they are not compulsory for visualizing the metrics in Grafana.

- **grafana_data:/var/lib/grafana**: 
  - This volume maps the Docker container's `/var/lib/grafana` directory to the `grafana_data` volume. It is used to persist Grafana data such as dashboards, users, and other settings across container restarts.

- **./grafana/provisioning/:/etc/grafana/provisioning/**: 
  - This volume maps the local `./grafana/provisioning/` directory to the container's `/etc/grafana/provisioning/` directory. It is used to provision Grafana configuration files at startup, including logging credentials.

- **./grafana/provisioning/datasources:/etc/grafana/provisioning/datasources**: 
  - This volume specifically maps the local `./grafana/provisioning/datasources` directory to the container's `/etc/grafana/provisioning/datasources` directory. It is used to provide default datasource configuration files, ensuring that your data sources are configured automatically when Grafana starts.

These volume mappings help manage Grafana configurations and data efficiently, ensuring that your setups and changes are preserved between restarts and deployments. However, they are not mandatory for basic functionality and visualizing metrics in Grafana.
</details></p>

<p><details>
<summary><strong>Loading Grafana DashBoard</strong></summary>
<br/>

| Add DataSource Connection (Add new Connection) | Add Prometheus Datasource |
|------------------------------------------------|---------------------------|
| ![Add DataSource Connection](uploads/0873651b013029c34020ebf04d5eb377/image.png) | ![Add Prometheus Datasource](uploads/9312ba782bce53b5b6cd710cd9f33e2e/image.png) |


**Import the DashBoard in Grafana**

### Steps to Add a Dashboard and Import a New One

| Step | Image |
|------|-------|
| 1. Click Dashboards in the primary menu. | ![Click Dashboards](uploads/5b614ea852e56d6cef9b0c5b1e1b87fd/image.png) |
| 2. Click New and select Import in the drop-down menu. | ![Click New and select Import](uploads/306ebfeb044d7aaba427f78a15666356/image.png) |
| 3. Perform one of the following steps:<br>- Upload a dashboard JSON file.<br>- Paste a Grafana.com dashboard URL or ID into the field provided.<br>- Paste dashboard JSON text directly into the text area.<br>- (Optional) Change the dashboard name, folder, or UID, and specify metric prefixes, if the dashboard uses any. | ![Perform steps](uploads/cc4f7687af28fc052e8092c3d72894a8/image.png) |
| 4. Select a data source, if required.<br>5. Click Import.<br>6. Save the dashboard. | ![Save the dashboard](uploads/c5d83d1124dd14f84d76813916fb54f0/image.png) |

</details></p>
</details></p>

<p><details>
<summary><strong> Recording Rules</strong></summary>
<br/>

- Recording rules allow you to precompute frequently needed or computationally expensive expressions and save their result as a new set of time series.

- Querying the precomputed result will then often be much faster than executing the original expression every time it is needed. This is especially useful for dashboards, which need to query the same expression repeatedly every time they refresh.

- ### An Example of Recording Rule are written in YAML.
```yaml
groups:
  - name: example
    rules:
    - record: code:prometheus_http_requests_total:sum
      expr: sum by (code) (prometheus_http_requests_total)
```

-  **Configuring `Prometheus.yml` to Configure evaluation interval for evaluating rules**
```yaml
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  scrape_timeout: 15s
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).
```

- **Configuring `Prometheus.yml` to Configure Recording Rules file location**
```yaml
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  - "/etc/prometheus/node_exporter_rules.yml"
```
##
<p><details>
<summary><strong>Sources for Recording rules</strong></summary>
<br/>

- [DEFINING RECORDING RULES](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
</details></p>

</details></p>

<p><details>
<summary><strong>III. AlertManager</strong></summary>
<br/>

- Alerting rules allow you to define alert conditions based on Prometheus expression language expressions and to send notifications about firing alerts to an external service. 

- Alerting Rules are written in YAML.
```yaml
groups:
- name: example
  rules:
  - alert: HighRequestLatency
    expr: job:request_latency_seconds:mean5m{job="myjob"} > 0.5
    for: 10m
    labels:
      severity: page
    annotations:
      summary: High request latency
```

- Configuring Alerting rules file in `Prometheus.yml` 
```yaml
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  - "/etc/prometheus/node_exporter_rules.yml"
```

- Create `alertmanager.yml` file configures Alert Notification in GMAIL
```yaml
route:
  receiver: 'monitoring_admin'
  # group_by: [ alertname ]
  repeat_interval: 30s #How long to wait before sending a notification again 
  group_wait: 15s #How long to wait to send a notification for a group of alerts
  group_interval: 15s #How long to wait before sending a notification about new alerts

receivers:
  - name: 'monitoring_admin'
    email_configs:
      - to: '<receiver's email id here>'
        from: '<your email id here>'
        smarthost: 'smtp.gmail.com:587'
        auth_username: '<your email id here>'
        auth_identity: '<your email id here>'
        auth_password: '<your app password here>' #rmlpddiiztbtyvnk
        headers:
          subject: 'Prometheus Mail Alerts'
```

- <details><summary> Create `auth_password` in GMAIL </summary>

  - Open your Google Account.
  - In the navigation panel, select Security.
  - Under “How you sign in to Google,” select 2-Step Verification  Get started.
  - Create App password and Add name of the app , copy the password and replace it in the 
    (alertmanager.yml)  ‘auth_password’

  </details>

- ### Docker-compose configuration for alertmanager
```yaml
alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager:/etc/alertmanager
      - alertmanager_data:/data
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--log.level=debug'
```

- Add alertmanager as target `address:port` in Prometheus.yml
```yaml
# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
           - <alertmanager_ip>:9093
```
<p><details>
<summary><strong>Sources For AlertManager</strong></summary>
<br/>

## Alertmanager Configuration and Settings

### Core Configuration Sources
- [File layout and global settings](https://prometheus.io/docs/alerting/latest/configuration/#file-layout-and-global-settings)
- [Route-related settings](https://prometheus.io/docs/alerting/latest/configuration/#route-related-settings)
- [Receiver](https://prometheus.io/docs/alerting/latest/configuration/#receiver)
- [Alertmanager Config in prometheus](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#alertmanager_config)


### Additional Resources
- [NOTIFICATION TEMPLATE EXAMPLES](https://prometheus.io/docs/alerting/latest/notification_examples/)
- [Alertmanager setup with docker-compose.](https://medium.com/javarevisited/monitoring-setup-with-docker-compose-part-3-alertmanager-5d0a2d4a5612#:~:text=First%20of%20all%2C%20add%20the,silence%20configurations%20to%20the%20volume.&text=This%20configuration%20contains%20information%20about%20which%20channels%20to%20send%20to.)
- [Customizing Alert Email Templates in Alertmanager](https://medium.com/@sanskaragrawalla/customizing-alert-email-templates-in-alertmanager-cda37527908d)
</details></p>
</details></p>


[Exporters Installation and Configuration Guide](https://dev.mystrand.org/ohm/oms/-/wikis/Prometheus-Exporters-Installation-and-Configuration-Guide)

[Intro to Monitoring PPT](https://docs.google.com/presentation/d/1pJAV7w2UedS-fr555qQQaYQ0LTFvI2BBiZoz3HBgd2w/edit?usp=sharing)
## 

<details>
<summary><strong>Run Services And View metrics</strong></summary>

To run the Docker Compose services, follow these steps:

1. Run the Docker Compose services:

    ```shell
    docker-compose -p <project_name> up -d <service_name>
    ```

    Replace `<project_name>` with your desired project name and `<service_name>` with the name of the service you want to run.

2. Verify that the services are running correctly:

    ```shell
    docker-compose -p <project_name> ps
    ```

    This command will display the status of all the services in your Docker Compose setup.

3. If any service fails to start, check the logs for that service:

    ```shell
    docker-compose -p <project_name> logs <service_name>
    ```

    Replace `<service_name>` with the name of the service you want to check.

<summary><strong>Viewing Metrics with MetricExposing</strong></summary>

After running the services, you can view the metrics exposed by MetricExposing:

1. Access the metrics endpoint:

    ```
    <ip_address_exporter>:<port>/metrics
    ```

    Replace `<ip_address_exporter>` with the IP address where the MetricExposing service is running and `<port>` with the port number where the metrics are exposed.

</details>
</details>

<details>
<summary><strong>Syntax Validation for Prometheus and Rule Files</strong></summary>

1. get into prometheus container  
```shell
docker exec -it prometheus sh
```
2. syntax validation for prometheus.yml
```shell
promtool check config <promtheus.yml_file_location_inside_container>
```
_Note: this command also validates rules files placed in prometheus.yml_

- syntax validation for rules file 
```shell
promtool check rules <rules_files_location_inside_container>
```

- **Testing Alert Rules**
  - Why Test Alert Rules?
    - Prevent false positives: Catches issues in your rules before they trigger unnecessary 
      alerts and fatigue your operations team.
    - Verify functionality: Confirms your rules fire under the right conditions based on 
      metric queries.
```shell
   promtool test rules test.yml
```
  - [validate syntax prometheus.yml](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
</details>

<p><details>
<summary><strong>Explore Prometheus UI</strong></summary>
<br/>

Prometheus offers a rich and intuitive user interface accessible through your web browser. By default, you can access the Prometheus UI on `http://localhost:9090`. Here are the key components and their functionalities:

## Prometheus Expression Browser

The Expression Browser is the primary tool for querying and visualizing data in Prometheus. It allows you to:
- **Enter PromQL Queries:** You can type Prometheus Query Language (PromQL) expressions to retrieve metrics data.
- **Graph Results:** Visualize the output of your queries in graphical form.
- **Table Results:** View the query results in a tabular format for detailed analysis.
- ![image](uploads/e1c91992ce2efb383b612f1e847dad2f/image.png)

## Alerts

The Alerts section displays the status of your configured alerts. You can:
- **View Firing Alerts:** See which alerts are currently active and firing.
- **View Pending Alerts:** Check alerts that are pending and might trigger soon.
- **Silence Alerts:** Mute specific alerts temporarily to avoid notification overload.
- ![image](uploads/fbffb669d8aa6012c4e883005e50cf76/image.png)

## Status DropDown

The Status dropdown menu provides detailed information about the Prometheus server and its components. The options include:

- **Runtime & Build Information:**
  - **Purpose:** Check the current runtime and build details of the Prometheus server.
  - **Use Case:** Verify whether the loaded configuration is successful after reloading the configuration.
  - ![image](uploads/84971eb388bc4a24342f5579264d5753/image.png)

- **TSDB Status:**
  - **Purpose:** Display statistics about the Time Series Database (TSDB) metrics.
  - **Use Case:** Gain insights into the health and performance of the TSDB, such as the number of active series, chunks, and storage usage.
  - ![image](uploads/01593c6569aa7daf1e18b31c5738caac/image.png)

- **Rules:**
  - **Purpose:** View all the recording and alerting rules currently loaded in Prometheus.
  - **Use Case:** Ensure that the added rules are present and functioning correctly. This is crucial for verifying that your monitoring and alerting logic is correctly implemented.
  - ![image](uploads/5f1097b3a5ebc15e9d5c5f35bb0263fb/image.png)

- **Targets:**
  - **Purpose:** Show the status of all the scrape targets.
  - **Use Case:** Verify that all the exporters and targets are up and running. This helps in troubleshooting connectivity issues and ensuring that all necessary metrics are being collected.
  - ![image](uploads/f021a9739c2dc5bb048c23aad2ec68fc/image.png)

### Example URL

To explore these features, navigate to the Prometheus UI at `http://localhost:9090`. From here, you can access the Expression Browser, Alerts, and Status dropdown to manage and monitor your metrics effectively.
</details></p>


<p><details>
<summary><strong>ReLoading Prometheus config without restarting Docker-container</strong></summary>
<br/>

1. **Reload using the HTTP endpoint (preferred method):**
```shell 
curl -X POST http://localhost:9090/-/reload
``` 

2. **Reload using the Hang Up signal:**
   1. Identify the PID:

    ```shell
       ps -ef | grep prometheus

    ```
    Example output:
    ```sql
     user       1234   5678  0 12:34 ?        00:00:00 /usr/local/bin/prometheus -- 
     config.file=/etc/prometheus/prometheus.yml
     user       2345   6789  0 12:35 ?        00:00:00 grep prometheus
     ```
   2. Send the Hang Up signal:

   ```shell
   sudo kill -HUP 1234
   ```
</details></p>

<p><details>
<summary><strong>Troubleshooting , General Errors and solution</strong></summary>
<br/>

<details>
<summary>Troubleshooting</summary>

If you encounter any issues, here are some troubleshooting steps:

1. **Check Docker Compose Logs**: Use `docker-compose logs <service_name>` to check the logs of specific services for any error messages.

2. **Inspect Docker Containers**: Run `docker-compose -p <project_name> ps` to list all containers and their status. Use `docker inspect <container_id>` to get detailed information about a specific container.

3. **Port Availability**: Make sure the ports specified in your Docker Compose file are not already in use by other services on the host machine.

4. **Update and Restart**: Sometimes, simply updating Docker and restarting the services can resolve issues related to outdated versions or transient errors.

</details>
![image](uploads/4a3c7f0fd67fb384d3ee6afd6aba61c0/image.png)

Sol: The host and port on which the exporter is not recognised. So the solution is to change the IP and port corresponding to the machine IP address on which exporter is running.
</details></p>
 

 