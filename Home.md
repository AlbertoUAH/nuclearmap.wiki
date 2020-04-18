**Welcome to the nuclearmap wiki!**
# Introduction
The main idea of this project is plotting, through cloud computing platforms such as Microsoft Azure, some nuclear test coordinates during Cold War (1947-1991).

# Tools
* **Microsoft Azure Cassandra DB**: for coordinates storage.
* **Microsoft Azure Web App**: for plotting map.
* **Ubuntu 16.04 terminal**: for Cassandra connection and data manipulation.
* **Python 2.7**: to build html page.

# Commands
You have two options:

`./script.bat`: in case you want to plot all coordinates.

`./script.bat -c country_name`: in case you want to plot coordinates filtered by country.
# Files
## _script.bat_
contains some commands to connect Cassandra DB, get the coordinates and call python script for html build.
## _generalQuery.cql_
In case you want to plot all coordinates, this script selects all coordinates from the database table.
## __countryFilteredQuery.cql__
In case you want to plot coordinates filtered by country, this script selects some coordinates filtered by country selected.
## __app.py__
To build html file

# Examples
## _script.bat_
![](https://github.com/AlbertoUAH/nuclearmap/blob/master/scriptbat1.PNG)
**Map**:
![](https://github.com/AlbertoUAH/nuclearmap/blob/master/html1.PNG)
## _script.bat -c USA_
![](https://github.com/AlbertoUAH/nuclearmap/blob/master/scriptbat2.PNG)
**Map**:
![](https://github.com/AlbertoUAH/nuclearmap/blob/master/html2.PNG)