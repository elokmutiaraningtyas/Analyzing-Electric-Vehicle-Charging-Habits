# EV Charging Station Analysis

## 1) Data Background
Electric vehicles are getting popular and apartment buildings are adding shared charging stations to their garages
With more demand comes a lot of competition for these charging ports
We want to help building managers understand when and how tenants use these shared chargers
The data lives in a PostgreSQL database holding session details like garage ID, user ID, start time, and duration

## 2) Analysis Method
We wrote SQL queries to figure out tenant charging habits
First we found out how many unique users share stations in each garage to see which buildings are most crowded
Next we identified the busiest days and times people start charging their cars
Finally we looked for users who might be hogging the chargers by averaging more than 10 hours per session

## 3) SQL Techniques Used
We used standard SQL commands to filter and group the dataset
COUNT DISTINCT helped us find the exact number of unique users without double counting them
WHERE clauses let us focus only on Shared chargers and ignore the private ones
GROUP BY and ORDER BY helped us rank the busiest garages and peak time slots
HAVING allowed us to filter the aggregated data to only show users who charge longer than 10 hours

## 4) Results & Conclusion
Garage Bl2 has the most shared users with 18 people competing for stations
The busiest time to plug in is Sunday at 5 PM with 30 sessions recorded
Friday at 3 PM is the second busiest time for the chargers
We found 6 specific users who average more than 10 hours per session
One specific user averages almost 17 hours per plug-in
Managers can use this info to set time limits during peak weekend hours or ask heavy users to move their cars sooner
