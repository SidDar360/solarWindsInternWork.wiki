# Log Analytics Dashboard

The goal of the project is to build a log analytics dashboard that will allow
a user to interact with a UI and 'search' for logs. 

## What is Log Analytics

Log analytics involves collecting, parsing, and analyzing log data to gain a better understanding of system behavior, troubleshoot issues, monitor performance, detect anomalies, and improve overall operational efficiency. This process is particularly important in large and complex IT environments where a multitude of systems and applications are running simultaneously and one would need to look at multiple streams of logs in order to troubleshoot a problem .

Key aspects of log analytics include:

1. Log Collection: Gathering log data from various sources, such as servers, applications, databases, network devices, and security systems. This can involve the use of log agents, log shippers, or other data collection mechanisms.

2. Log Parsing: Breaking down log entries into structured data, which makes it easier to analyze and interpret. This often involves extracting relevant fields, timestamps, and other information from the raw log entries.

3. Log Storage: Storing log data in a central repository or database for easy retrieval and analysis. This can be done using solutions like Elasticsearch, Splunk, Logstash, or other log management systems.

4. Log Analysis: Applying various analytical techniques to gain insights from the log data. This may involve searching for specific patterns, identifying trends, correlating events, and detecting anomalies. This also includes user searching for information (not different from grep but across files and across different sources)

5. Monitoring and Alerting: Setting up real-time monitoring of log data to receive alerts and notifications when predefined conditions or thresholds are met. This helps in proactively addressing issues before they escalate.

### Scope of the Project
1. Log Collection -> This is out of scope from a deliverable standpoint but you would need to write a program that can generate logs (in JSON format) so that you can do the other parts

2. Log Parsing -> This is out of scope too as a general solution but you would need to parse the log lines before you can store it so some degree of parsing is needed. You would need to spend some time understanding how to parse log lines and how to store them efficiently to make it easier to query data performantly. 

3. Log Storage -> You will be writing the log lines in [Apache Parquet](https://parquet.apache.org/). Initially store these files in the local filesystem. In a later phase, once we can build out the basic analytics dashboard, you will write to cloud based object stores which introduces new challenges that we would need to overcome. 

4. Log Analysis -> The main focus of the project. This has two component: 

   a. Dashboard -> to showcase the project

   b. Query Engine -> What serves the answers to the dashboard

5. Monitoring & Alerting -> This is out of scope of the project. 


## Project Goals

1. Gain a comprehensive understanding of business goals and learn the process of developing software systems that provide value to users.
2. Develop code that is easy to maintain.
3. Create a responsive user experience featuring high-quality charts and fast search capabilities.

## Non Functional Project Goals

1. All code will be on Github. 
2. You will use Github Actions to automate build tasks to generate artifacts.
3. Automated unit tests are required. Automation is done using Github Actions. 
4. Clean well-formatted code that is maintainable with good comments is an art. Lets work to cultivate that practice. Code is written once and read many times. Emphasize for clarity. Prefer simplicity to cleverness. 


