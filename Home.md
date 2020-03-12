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




