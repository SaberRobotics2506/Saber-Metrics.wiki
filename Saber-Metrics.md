# The Saber Metrics System

The Saber Robotics Telemetry Applications (Collectively named Saber-metrics) is a series of applications, databases, and tools used together to identify and monitor the success of robots competing in FIRST Robotics Competitions. We created several applications in Android Studio that are primarily used on Kindle Fire Tablets. These applications are:

* Saber Metrics (PIT) - Gathering information about a team's robot that can easily be observed or discussed with others (Number of Wheels, Drive-train, etc).
* Saber Metrics (Match) - Gathering information about a team's robot based solely on how they perform in their matches (points scored, objectives achieved etc).

All of the data collected through Saber-Metrics is linked and compiled in SQL through "data-views" for easier interpretation of the data by humans. Additionally, 

Once this information in collected from the tablets, it is sent and stored on a remote SQL Database via Bluetooth and the raw data from the devices will be stored as `*.smet` files on the remote machine. From there, saved queries, SQL Views and other modes of data analysis can be used to decipher the data. Eventually, we plan to develop a new application, which members can put on their phones in order to sync up with our SQL Database to increase visibility in how team's are performing.