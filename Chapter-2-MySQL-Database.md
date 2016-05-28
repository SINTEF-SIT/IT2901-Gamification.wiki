# Chapter 2 - MySQL Database
This page will show you how to set up the MySQL database and detail the contents of the database.

## 2.1 How to set up the MySQL Database
1. First set up the server (see [**Chapter 1 - Server Setup**](https://github.com/vegather/IT2901-Gamification/wiki/Chapter-1-Server-Setup)).
2. Then there are two ways you can set the server up either through MySQL Workbench or through importing the SQL script.

### 2.1.1 Selecting desired MySQL CREATE Script
The project has been developed with three different CREATE scripts.

1. **CoSSMunity Empty.sql** is only the structure of the database, and does not contain any data, except for the tables.
2. **CoSSMunity Bare Bones.sql** is both the structure of the database and the minimum of required data for the system to work properly. It contains dummy achievements, ranks and score types which can be used for this project.
3. **CoSSMunity Dummy Data.sql** is both the structure of the database and test data used during this project. This contains dummy households with dummy values for each household in the different household_<insertTable> tables.

### 2.1.2 Setting up through MySQL CREATE Script through phpMyAdmin
1. Open phpMyAdmin through the IP or URL, depending on which you are using.
2. Login with your user information.
3. Click the **Import** button at the top of the page.
4. Browse to the **<ScriptName>.sql** and leave the settings as default unless you want to make advanced changes. Then press the **Go** button.
5. The database should now be set up in phpMyAdmin.

### 2.1.3 Setting up through MySQL Workbench
1. Open the CoSSMunity.mwb file in MySQL Workbench.
2. Open the **Database** menu in the top of MySQL Workbench.
3. Click **Forward Engineer** (**Ctrl+G** also opens it).
4. Input connection information for the server/database and click next.
5. No changes required on this page unless you want to make advanced changes. So just leave it at default settings and click next.
6. Make sure **Export MySQL Table Objects** is checked. Nothing else needs to be checked unless you want to make advanced changes. Click next to advance.
7. Click next unless you want to make advanced changes to the generation script.
8. MySQL Workbench should now have connected to the server and set the database up.

***

## 2.2 Description of Database
### 2.2.1 household Table
The **household table** contains the information around the household. It contains these fields:
* **household_id**, which is the same unique identifier in the CoSSMic system/database.
* **neighbourhood**, which is the location input from the EmonCMS.
* **username**, which is the same username from the CoSSMic system which appears as the households public identifier on leaderboards and such.
* **email_hash**, which is the MD5 hash of the email which is used to fetch the households Gravatar image for the leaderboards.
* **joined**, which is the date when the household joined the CoSSMunity. It is used to check for achievements pertaining how long a household has been part of the CoSSMunity.
* **residents**, which is the number of residents currently living in the household. Not in use, but the idea is to use this to better calculate scores.
* **house_type**, which is the type of house a household is. Could be anything from Terraced house, Single-family detached home or Apartment. Not in use, but the idea is to use this to better calculate scores.
* **size**, which is the size of the household in square meters. Not in use, but the idea is to use this to better calculate scores.
* **age**, which is the age of the household in years. Not in use, but the idea is to use this to better calculate scores.
* **electric_heating**, which is whether the household has electric heating or not. Not in use, but the idea is to use this to better calculate scores.
* **electric_car**, which is how many electric cars the household has. Not in use, but the idea is to use this to better calculate scores.

### 2.2.2 score_type Table
The **score_type** table contains the different score types in the CoSSMunity. It contains these fields:
* **score_type_id**, which is the unique identifier for the score type. Currently the accepted values are 0-4, where 0 is Total Score, 1 is PV Score, 2 is Grid Score, 3 is Scheduling Score and 4 is Sharing Score
* **score_type_name**, which is the name of the score type.

**Note**: Total Score is the only score that is the households overall score over the entirety of the CoSSMunity meaning there is only one row per household, while the other four scores are on a monthly basis, with a new row being created each month.

### 2.2.3 household_scores Table
The **household_scores** table contains score values that a household has gained and which type of score it is and when they gained it. It contains these fields:
* _**household_household_id**_, which is a foreign key to the household table and is part of the primary key for this table.
* _**score_type_score_type_id**_, which is a foreign key to the score_type table and is part of the primary key for this table.
* **date**, which is the date this score was added/updated/earned and is part of the primary key for this table.
* **value**, which is the value of the score they earned.

### 2.2.4 rank Table
The **rank** table contains the different ranks, requirements and the URL for the image for the rank in the CoSSMunity. It contains these fields:
* **rank_id**, which is the unique identifier for the ranks.
* **rank_name**, which is the name of the rank.
* **requirement**, which is the score requirement to obtain the rank.
* **rank_image**, which is the URL for the image of the rank.

### 2.2.5 household_ranks Table
The **household_ranks** table contains the ranks the household can and have obtained. It contains these fields:
* _**household_household_id**_, which is a foreign key to the household table and is part of the primary key for this table.
* _**rank_rank_id**_, which is a foreign key to the rank table and is part of the primary key for this table.
* **date_obtained**, which is the date that the household obtained the rank. It is null if they haven't obtained the rank.

### 2.2.6 achievement Table
The **achievement** table contains the different achievements, their description and the URL for the image for the achievement in the CoSSMunity. It contains these fields:
* **achievement_id**, which is the unique identifier for the achievements.
* **achievement_name**, which is the name of the achievement.
* **description**, which is a description of how an household can achieve the achievement.
* **achievement_image**, which is the URL for the image of the achievement.

### 2.2.7 household_achievements Table
The **household_achievements** table contains the different achievements that a household can and has achieved. It contains these fields:
* _**household_household_id**_, which is a foreign key to the household table and is part of the primary key for this table.
* _**achievement_achievement_id**_, which is a foreign key to the achievement table and is part of the primary key for this table.
* **achieved**, which is whether or not an household has achieved and achievement.
* **date_achieved**, which is the date when the household achieved the achievement.

***

## 2.3 Enhanced Entity-Relationship Model
![Enhanced Entity-Relationship Model](https://raw.githubusercontent.com/vegather/IT2901-Gamification/master/Wiki%20Resources/EER%20Model.png?token=AIZfcebvy2yTFChHwsQR9hbkBM1Ml8wxks5XQuGNwA%3D%3D)