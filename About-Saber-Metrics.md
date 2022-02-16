# The Saber Metrics System

## Current Tech

The Saber Robotics Telemetry Applications (Collectively named Saber-metrics) are a series of applications, databases, and tools used together to identify and monitor the success of robots competing in FIRST Robotics Competitions. We created several applications in Android Studio that are primarily used on Kindle Fire Tablets. These applications are:

* Saber Metrics (PIT) - Gathering information about a team's robot that can easily be observed or discussed with others (Number of Wheels, Drive-train, etc).
* Saber Metrics (Match) - Gathering information about a team's robot based solely on how they perform in their matches (points scored, objectives achieved etc).

this repository contains the 2022 Rapid React Saber Metrics (Match) application

## Data Collection

All of the data collected through Saber-Metrics is linked by team number and is compiled in SQL through "data-views" for easier interpretation of the data by humans. Additionally, all data submitted will be recorded in `*.smet` files on the device hosting the SQL server.

Once data is stored, it can be saved as queries, SQL Views and other modes of data analysis can be used to decipher the data.

## Future Projects

**Eventually, we plan to develop a new application, which members can put on their phones to sync with our SQL Database to increase visibility in how team's are performing.**