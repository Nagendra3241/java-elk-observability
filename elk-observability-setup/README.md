# ELK Observability Setup for Java Applications (Java 17)

## 📌 Overview
This project demonstrates centralized logging using the ELK stack.  

Logs from a Java application are collected using Filebeat, processed in Logstash, stored in Elasticsearch, and visualized in Kibana.

**Log Flow:**  
Java App → Filebeat → Logstash → Elasticsearch → Kibana
---

## ⚙️ Setup Steps

### 1. Prepare Java Application
      - Take any Java application you want to monitor.  
      - Ensure the project has a valid `pom.xml` if using Maven.  

---

### 2. Install Java 17 and Maven(App Server)
       sudo apt update
       sudo apt install openjdk-17-jdk -y
       sudo apt install maven -y
Check versions:
      java -version
      mvn -version

---

### 2. Configure ELK Components(ELK Server)

#### Elasticsearch
    Path: /etc/elasticsearch/elasticsearch.yml

#### Logstash
    Path: /etc/logstash/conf.d/logstash.conf

#### Kibana
    Path: /etc/kibana/kibana.yml

#### Filebeat
   Path: /etc/filebeat/filebeat.yml

👉 Use configs from `configs/` folder

---
### 3 Build Java Application(App Server)
cd /path/to/your/java/project
mvn clean package
This will generate a JAR file in the target/ directory, e.g., target/app.jar.
Run Application
nohup java -jar app.jar > app.log 2>&1 &
---

## 🔄 Log Flow (Important)

1. App Writes Logs 
    Your application outputs lines like '2025-06-01 10:00:00 ERROR Something failed' to /home/ubuntu/app.log on the client server. 

2. Filebeat Detects New Lines
    Filebeat uses inode-based file tracking to detect when new lines are added to app.log and immediately ships them to Logstash on port 5044.

3. Logstash Receives on Port 5044
    Logstash accepts the incoming Beats protocol connection and receives the raw log event.

4. Grok Filter Parses the Log 
Logstash applies the grok pattern to extract structured fields: timestamp, loglevel (INFO/WARN/ERROR), and log_msg as separate searchable fields.

5. Elasticsearch Indexes the Event
 The structured log document is sent to Elasticsearch and stored in a daily index named app-logs-YYYY.MM.dd for fast retrieval.

6. Kibana Displays the Logs
 Kibana queries Elasticsearch via REST API and renders logs in the Discover view and on your custom dashboards in real time.

---

## 📊 Kibana Usage

1. Open: http://<ELK_IP>:5601  
2. Go to Stack Management → Index Pattern  
3. Create:
   app-logs-*  
4. Go to Discover → view logs  

---

## 📈 Useful Dashboards

- Error logs (ERROR filter)
- Log level distribution (INFO/WARN/ERROR)
- Logs per minute (traffic)
- Failure spike detection

## 🌐 Ports

- 22 → SSH  
- 5044 → Logstash  
- 9200 → Elasticsearch  
- 5601 → Kibana  
---

## 🛠️ Troubleshooting

- Check services status  
- Verify ports  
- Check config paths  

---

## 🚀 Future Improvements

- Add security (TLS)
- Add alerting (Slack)
- Deploy on Kubernetes
- Integrate AI log analysis

---

## 📄 Documentation

Detailed PDF available in:
 docs/ELK_Observability_Setup.pdf

---

## 💡 Note

Configs in `configs/` are reference files.  
Actual configs must be placed under `/etc` paths in server.

