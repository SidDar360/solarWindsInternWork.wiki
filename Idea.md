# Log Analytics Dashboard

The goal of the project is to build a log analytics dashboard that will allow
a user to interact with a UI and 'search' for logs. 

## Project Goals

1. Gain a comprehensive understanding of business goals and learn the process of developing software systems that provide value to users.
2. Develop code that is easy to maintain.
3. Create a responsive user experience featuring high-quality charts and fast search capabilities.

## Non Functional Project Goals

1. All code will be on Github. 
2. You will use Github Actions to automate build tasks to generate artifacts.
3. Automated unit tests are required. Automation is done using Github Actions. 
4. Clean well-formatted code that is maintainable with good comments is an art. Lets work to cultivate that practice. Code is written once and read many times. Emphasize for clarity. Prefer simplicity to cleverness. 
5. All feature development will be in branches during development. When feature is ready, create a PR and after review approval, merge to master branch. Master branch at all times is the 'shipping' version. 
6. Read and adhere to https://rufilboss.substack.com/p/mastering-the-art-of-git-commit-messages 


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

2. Log Parsing -> For the scope of the project, restricted to JSON parsing of Syslog, HTTP and OTEL payloads (will be explained later). You would need to spend some time understanding how to parse log lines and how to store them efficiently to make it easier to query data performantly. 

3. Log Storage -> You will be writing the log lines in [Apache Parquet](https://parquet.apache.org/). Initially store these files in the local filesystem. In a later phase, once we can build out the basic analytics dashboard, you will write to cloud based object stores which introduces new challenges that we would need to overcome. 

4. Log Analysis -> The main focus of the project. This has two component: 

   a. Dashboard -> to showcase the project

   b. Query Engine -> What serves the answers to the dashboard

5. Monitoring & Alerting -> This is out of scope of the project. 

## Sketch
![idea_sketch](https://github.com/SidDar360/solarWindsInternWork/assets/4858910/e0ad0399-f8ad-4ffb-81b7-05f533e53183)

### Components
The components of the above diagram

1. Log Source - this is the program that will write which will generate JSON formatted log lines. One could customize https://github.com/mingrammer/flog
2. Receiver - a HTTP based log receiver (think FastAPI or similar). Initial phase support HTTP and in future one can extend to OTEL (and maybe syslog). The receiver will receive JSON log lines from the log source and parses them and stores the log lines in DuckDB
3. [DuckDB](https://duckdb.org) - an open source in-process SQL OLAP database management system which holds the records for sometime (before they are uploaded to object store)
4. Metadata - this is a service that holds information about what file is in DuckDB and what is in object store in order to facilitate running the appropriate queries in the right place. 
5. Uploader - A service that reads data from DuckDB and uploads to Object store periodically (say 2 hours) in [Apache Parquet](https://parquet.apache.org) format. 
6. Object store - A location where the Parquet files are located. For the first phase, this runs on the local filesystem.  
7. Queryer - A service that receives the user queries (e.g: show me logs in the last 30 mins with string "Access Denied"). The queryer receives the user request and checks with metadata service where the files are located, and calls the appropriate queryer to run the query and gathers all the result. This follows the [Scatter-Gather pattern](https://www.gaurgaurav.com/patterns/scatter-gather/). The metadata service tells us which files to look for and run parallel queries against them and returns the result. 
8. Dashboard - A service that is the backend for the UI that can make the queries to the Queryer and returns HTML/JSON  to the user. This can be a streamlit application or something similar. 




