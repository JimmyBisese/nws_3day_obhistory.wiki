The GitHub repository 'nws_3day_obhistory' is a proof of concept python project that takes climate data from 
the U. S. National Weather Service (NWS) "Weather observations for the past three days" (3 Day Observed History) HTML pages
and stores data in a MySQL database.  This data is is considered provisional.  There are over 2,400 weather stations that have data available through the 3 Day Observed History HTML pages, and many of them have data that is not otherwise available if the site is not a formal NWS station, but part of the aviation .

In addition to the python code to collect and store the data, the project also has a PHP/Javascript web-application for viewing the stored weather data.  The web-application provides access to the weather data in both chart and table formats.  
Data is provided to both formats using a simple API. The chart format allows users to select 2 weather stations and compare the air-temperature and air-pressure data.  The chart format uses the HighCharts(tm) (http://www.highcharts.com/) HighStock API which allows users to zoom-in and pan time series data.  The table format uses Datables JQuery plugin (https://www.datatables.net/) and offers responsive tables containing all the data from the original NWS page in a simple table paging interface.

The repository is considered a proof of concept because it offers a simple method to re-purpose environmental data - in this case weather observations - using a set of scripts and open-source tools that provide a robust platform for viewing and comparing data from multiple sites.   

