# IoT_Analytics_Data_Warehouse_Design

This project implements a Star Schema–based data warehouse in MySQL for analyzing large-scale IoT sensor data. It is designed to support fast analytical queries such as time-based trends, device performance analysis, and anomaly detection.

The schema consists of a central fact table (fact_sensor_event) connected to multiple dimension tables including time, device, sensor, and location. This structure enables efficient aggregations and simplifies complex analytics queries.

The database is populated with large synthetic datasets to simulate real-world IoT workloads, making it suitable for DBMS projects, data engineering practice, and interview preparation.

Key Features:

Star schema optimized for OLAP queries

Time-series analytics support

Scalable design for millions of records

Industry-aligned data warehouse modeling

Use Cases:

Sensor trend analysis

Device health monitoring

Anomaly detection

Location-based analytics

This project demonstrates a practical and scalable approach to IoT analytics using relational data warehousing principles.
