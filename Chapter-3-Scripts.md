# Chapter 3 - Scripts
This chapter will explain what the scripts do and the steps the go through. They can all be called trough the URL [/var/www/html/php/scriptName.php?parameter1=parameter&parameter2=parameter](/var/www/html/php/scriptName.php?parameter1=parameter&parameter2=parameter)

## 3.1 setupHousehold.php
This is the script that is used to set the household up in the household table and make sure all the connections between the tables are made. For the household to be connected to the CoSSMunity, this script needs to be run once with the household information. It takes the parameters "household_id", "username" and "email_hash". The script goes through these steps:

1. Creates connection to database
2. Checks if parameters are set and sets them
3. Checks username availability
4. Inserts the household into the household table with the information provided in the parameters
5. Retrieves the all achievements, then connects the household_id to the achievements, then sets the first achievements as achieved (it is an achievement for simply signing up to the CoSSMunity)
6. Retrieves all the ranks, then connects the household_id to the ranks, then sets the first rank as obtained
7. Creates the scores for the household with 0 score so that they can be represented on leaderboards
8. Household should now be set up correctly

## 3.2 retrieveWidgetInformation.php
This script retrieves the data that will go into the widget. It takes the parameter "household_id". It retrieves the percentage of progress of the household to the next rank, the id of the rank they are currently on and the leaderboard for the month they are in. It goes through these steps:

1. Creates connection to database
2. Checks if parameter has been set and sets it
3. Retrieves the percentage and current rank_id for the household
4. 

## 3.3 retrieveTip.php

## 3.4 retrieveLeaderboards.php

## 3.5 retrieveHouseholdAchievements.php

## 3.6 retrieveHouseholdRanks.php

## 3.7 updateHouseholdScores.php

## 3.8 updateHouseholdAchievements.php