# Data Collection & Processing

## Data Collection

Data is collected using the Saber-Metrics application which can be deployed to android devices for scouters to use.

## Data Processing

### Temporary Data Storage
When you submit data in the Saber-Metrics app, it will be stored in a serializable Kotlin data object which will be converted into the JSON format and saved to the following directory on your Android device as a `*.scout` file:

`/storage/emulated/0/Android/data/com.example.frc_scouting/files`

The name of the file written will follow the pattern of `teamNumber-matchNumber.scout`, where `teamNumber` and `matchNumber` are the team and match number in the form submission. Using this naming schema, we can guarantee that there will be no duplicate data entries logged, and that corrected entries will automatically overwrite an existing *.scout file.

After competitions, we normally will manually transfer these files from our scouting devices to the computer with [Microsoft SQL Server](https://en.wikipedia.org/wiki/Microsoft_SQL_Server) installed.

### SQL Builder
The [SQL Builder](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/sqlBuilder.py) is responsible for parsing all `*.scout` files it can find within the current working directory and building a list of queries. Once the [SQL Builder](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/sqlBuilder.py) has finished building it's queries, it will write them to a file named `sqlBuilderOutput.sql` which you will manually have to run against the database. You can run the [SQL Builder](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/sqlBuilder.py) on Windows by running this [Windows Command File](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/run-py.cmd).

**Example Query Output:**
```sql
INSERT INTO [Scouting 2022].[dbo].[MatchMaster1](Column0, Column1)VALUES(Data0, Data1) --Generated SQL Query
```
Note: Each `*.scout` file will generate it's own query.

For more information on how the [SQL Builder](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/sqlBuilder.py) works check out the comments in the [SQL Builder](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/sqlBuilder.py) python script!