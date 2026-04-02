# Observability Stack (Prometheus + Grafana)

## Overview

This project is a simple monitoring setup using Prometheus and Grafana to track system metrics like CPU and memory usage. I built it to get a better understanding of how observability tools work in practice.
This setup monitors system-level metrics from a local machine using Node Exporter.

## Stack

* Prometheus
* Grafana
* Node Exporter
* Docker

## How to Run

Clone the repo and run:

docker-compose up

Then access:

- Grafana: http://localhost:3000  
- Prometheus: http://localhost:9090  

## What I Did

* Set up Prometheus to collect system metrics
* Used Node Exporter to expose CPU and memory data
* Connected Grafana to Prometheus
* Built a dashboard to visualise the metrics
* Added panels for CPU usage and available memory
* Used PromQL queries to retrieve metrics for the dashboard

## What I Learned

* How metrics are collected and stored using Prometheus
* How to query data using PromQL
* How to build and customise dashboards in Grafana
* The basics of monitoring and observability

## Challenges & Solutions

* Had issues getting Grafana to connect to Prometheus at first, which turned out to be a wrong URL. Fixed it by correcting the data source and testing the connection.
* Grafana’s UI was a bit confusing initially, especially the query builder. Switching to code mode made it much easier to write and understand queries.

## Future Improvements

- Add alerting using Prometheus Alertmanager  
- Monitor additional metrics such as disk and network usage
- Improve dashboard design and add more detailed panels  
- Deploy the stack to a cloud environment instead of running locally  

## Screenshots

### Grafana Dashboard
![Grafana Dashboard](dashboard.png)

### Prometheus Targets
![Prometheus Targets](targets.png)

