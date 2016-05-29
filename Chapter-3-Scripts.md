# Chapter 3 - Scripts
This chapter will explain what the scripts do and the steps they go through. Those using $_GET requests can be accessed trough the URL [serverLocation/var/www/html/php/scriptName.php?parameter1=value1&parameter2=value2](serverLocation/var/www/html/php/scriptName.php?parameter1=value1&parameter2=value2)
Example: [http://178.79.153.226/php/updateHouseholdAchievements.php?household_id=0](http://178.79.153.226/php/updateHouseholdAchievements.php?household_id=0)

Example of an URL used before the project was deployed to the CoSSMic repository which doesn't exist anymore:
[178.79.153.226/php/setupHousehold.php?household_id=52&username=Anonymous&email_hash=iojdw729dsau2js&neighbourhood=Trondheim](178.79.153.226/php/setupHousehold.php?household_id=52&username=Anonymous&email_hash=iojdw729dsau2js&neighbourhood=Trondheim)

Those using a $_POST request has to be accessed this way or similar:

`$("#join-cossmunity-button").click(function() {`

   `var data = {`
       `household_id : 100, //list.data.id,`
       `username     : list.data.username,`
       `email_hash   : CryptoJS.MD5(list.data.gravatar).toString(),`
       `location     : list.data.location`
   `};`

   `console.log(data);`

   `$.ajax("http://178.79.153.226/php/setupHousehold.php", {`

       `data: data,`
       `dataType: "json",`
       `method: "POST",`
       `type: "POST",`
       `success: function(data) {`
           `alert("Success");`
           `console.log("Success");`
       `},`
       `error: function(wtf, status, error) {`
           `console.log(wtf);`
           `console.log(status);`
           `console.log(error);`
       `}`
   `});`

`})`

`var url = "http://178.79.153.226/php/retrieveLeaderboards.php?callback=?&household_id=" + list.data.id + "&leaderboard_mode=timed&start_date=" + startString + "&end_date=" + endString;`


Scripts using database connection, retrieve the connection info that is stored in the [config.ini file](https://github.com/vegather/IT2901-Gamification/blob/master/config.ini) in order to connect to the database. When changing database connection information, changes only need to be done within the config.ini file.

## 3.1 setupHousehold.php
This is the script that is used to set the household up in the household table and make sure all the connections between the tables are made. For the household to be connected to the CoSSMunity, this script needs to be run once with the household information. It takes the parameters integer "household_id", string "location" (is the neighbourhood identifier as of this version), string "username" and string "email_hash". The script goes through these steps:

1. Creates connection to the database
2. Checks if parameters are set and sets them
3. Checks username availability
4. Inserts the household into the household table with the information provided in the parameters
5. Retrieves the all achievements, then connects the household_id to the achievements, then sets the first achievements as achieved (it is an achievement for simply signing up to the CoSSMunity)
6. Retrieves all the ranks, then connects the household_id to the ranks, then sets the first rank as obtained
7. Creates the scores for the household with 0 score so that they can be represented on leaderboards
8. Household should now be set up correctly

**NOTE:** The script does not have a graceful way of handling if a household_id is in the database already, and will return an HTTP response "500 Internal Server Error" in the case that the id is already in the database.

## 3.2 retrieveWidgetInformation.php
This script retrieves the data that will go into the widget. It takes the parameter integer "household_id". It retrieves the percentage of progress of the household to the next rank, the id of the rank they are currently on and the leaderboard for the month they are in. It goes through these steps:

1. Creates connection to the database
2. Checks if parameter has been set and sets it
3. Retrieves the percentage and current rank_id for the household and puts it into the result array
4. Retrieves the neighbourhood of the household for use to retrieve leaderboard
5. Retrieves the monthly leaderboard and puts it into the result array
6. Encodes the result to JSONP and sends it to the household
7. Widget information should now appear on the client

## 3.3 retrieveTip.php
This script will retrieve a random tip from the tips array and return it to the expanded widget. It takes the parameter integer "household_id" even though it isn't used for anything in the script at this moment. It goes through these steps:

1. Sets up the tips array
2. Checks if parameter has been set and sets it
3. Retrieves a random tip from the tips array
4. Encode the retrieved tip to JSONP and sends it to the household
5. Tip should now appear in the tip tab of the expanded widget

## 3.4 retrieveLeaderboards.php
This script will retrieve the leaderboards from the database. It takes the parameters string "household_id" and string "leaderboard_mode", where leaderboard mode is either "total" or "timed", string "start_date" and string "end_date" which aren't used for total leaderboard mode, and respectively represent the time span of the leaderboard you want. It returns the leaderboard the household requested, if timed, monthly will retrieve 30 days from today, quarterly will retrieve 90 days from today and yearly will retrieve 365 days from today. Total will retrieve the total score of the households without a time span.

1. Creates connection to the database
2. Checks if parameters have been set and sets them
3. Checks which leaderboard_mode has been requested
4. If timed, checks that time span has been set
5. Retrieves the neighbourhood for the household requesting, for use in the retrieval of leaderboard
6. Retrieves the leaderboard from the database
7. Finds the index of the requesting household position in the leaderboard and adds it to the result array
8. Removes household_id from the leaderboard array, as it isn't needed on the client
9. Adds the leaderboard to the result array.
10. Encodes the result to JSONP and sends it to the household
11. Leaderboard should now appear on the client

## 3.5 retrieveHouseholdAchievements.php
This script will retrieve all the achievements for the household. It takes the parameter integer "household_id". It returns the achievements name, description, id and if it has been achieved by the household. It goes through these steps:

1. Creates connection to the database
2. Checks if parameter has been set and sets it
3. Retrieves the achievements and if they have been achieved by the household from the database
4. Encodes the result to JSONP and sends it to the household
5. Achievements should now appear on the client

## 3.6 retrieveHouseholdRanks.php
This script will retrieve all the ranks in the system and the households current progress on them. It takes the parameter integer "household_id". It returns the rank_id and percentage of progress. It goes through these steps:

1. Creates connection to the database
2. Checks if parameter has been set and sets it
3. Retrieves the rank_id and percentage of progress from the database
4. Encode the result to JSONP and sends it to the household
5. Ranks should now appear on the client

## 3.7 updateHouseholdScores.php
This script will update the households scores for the month. Currently the dates it use are based on the previous months start and end date. It takes the parameters integer "household_id" and the data on power throughput and such from the household. The system doesn't currently retrieve energy data as we didn't have time to make a Cron job nor test the script up against actual energy data. Total score calculation might also have to change if you're planning to calculate multiple times in one month, as it currently adds the different scores each time you run the script, without subtracting the earlier score for this month, that's stored in the database. It goes through these steps:

1. Creates connection to the database
2. Checks if parameters have been set and sets them
3. Sets up some variables for use in the script
4. Retrieves the multipliers for the score types
5. Calculates the scores based on the power throughput data and multipliers
6. Does a check if the score type already exists for household in database
7. Inserts it into the database if 6. isn't the case
8. Updates the score in the database based on values calculated in 5.
9. Does a check if a new rank has been obtained and updates it if one has been obtained
10. Scores and rank should have been updated for this month

## 3.8 updateHouseholdAchievements.php
This script will update the households achievements. It takes the parameters integer "household_id". The information the script retrieves from the database are, date joined from household, total score and scores between specific dates from household_scores and which achievements that the household has not achieved from household_achievements. The system doesn't currently run the script because we didn't have time to make a Cron job. To add a new achievement you have to write code for it and also add it in the database. The script goes through these steps:

1. Creates connection to the database
2. Checks if parameters have been set and sets them
3. Sets up some variables for use in the script
4. Retrieves list of achievements that the household has not achieved
5. Retrieves when the household joined
6. Retrieves the households total score
7. Checks if the household has achieved any new achievements and updates the achievements if any are achieved