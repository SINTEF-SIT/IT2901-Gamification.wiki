# Chapter 4 - Scoring System
This chapter will describe how the scoring system works

## 4.1 Score
This system is based around five different score types, which are total score, PV score, grid score, scheduling score and sharing score. We wanted to give users points between 80 and 200 each month for each score type (except total score) as we wanted an easy to understand but not insignificant score range. This was to help users feel like catching up to the other users wasn't as tough as it would have seemed if the range was in the millions, which would also help incentivize them. This is also why we have multipliers in the [config.ini file](https://github.com/vegather/IT2901-Gamification/blob/master/config.ini), in order to make sure none of the scores were insignificant and that each score would arrive somewhere in that range.

## 4.2 Score Types
### 4.2.1 Total Score
Total score only has one entry per household in the database and it's ID = 0. It is based around the sum of all the other score types. It is calculated via this formula:

`Total score = PV score + grid score + scheduling score + sharing score`

### 4.2.2 PV Score
PV score has one entry per household per month in the database and it's ID = 1. It is based around the consumption the households own PV energy. It is calculated via this formula:

`PV score = multiplier*(households monthly production/households monthly consumption)`

### 4.2.3 Grid Score
Grid score has one entry per household per month in the database and it's ID = 2. It is based around the consumption of power from the grid. It is calculated via this formula:

`Grid score = multiplier*(1/households monthly consumption)`

### 4.2.4 Scheduling Score
Scheduling score has one entry per household per month in the database and it's ID = 3. It is based around the households flexibility with scheduling it's electronic appliances. It is calculated via this formula:

`Scheduling score = multiplier*(households monthly number of scheduled devices/households total number of devices)`

### 4.2.5 Sharing Score
Sharing score has one entry per household per month in the database and it's ID = 4. It is based around the amount of the households produced power shared with the households neighbourhood or grid. It is calculated via this formula:

Sharing score = multiplier*(households monthly sharing/households monthly consumption)