# Future work

## Fix links on the wiki
The kinks on the wiki does now go to the position the pages has on the git repository that were used to develop the system. They need to be changed so the links correctly points to their new position.

##7.1 Gamification tuning
The calculations that is already implemented, can be a good idea for how households would be able to gain points each month. However this system has not been tested with real household data from the users in Germany and Italy and would therefore need to be tested and fine tuned to be a fair and competitive system. The calculation are described more in chapter 4 [Scoring System](https://github.com/vegather/IT2901-Gamification/wiki/Chapter-4---Scoring-System).

##7.2 Scheduled updates
The system needs to be able to update the leaderboard and the ranking of the household each day and also update the achievements. A suggestion is to implements a cron job. A cron job is a timed based scheduler that can schedule tasks to be performed at fixed times.

##7.3 Change of images
In the design of the CoSSMunity page and the widget there are several images that are in use as placeholders. These images will have to be replaced with images that are created for, and owned by SINTEF or CoSSMic.

##7.4 Neighbourhood
This addition will give the user the possibility to compare their collective neighbourhood score with other neighbourhoods. The database is designed in such a way that it would be easy to add an extra table for the neighbourhoods with the field's neighbourhood_id, neighbourhood_name and possibly location and other fields necessary for the system. When this is added add a field with neighbourhood_id as a foreign key into the household_scores table. Then it should be possible to retrieve scores sorted on neighbourhoods. 

##7.5 Personalized tips
Currently the tips displayed on the widget are general tips that anyone could use to improve their power consumption and power efficiency. We would instead have wished to implement personalized tips that can tell the specific household what to do to improve their score for the next month.  We have created a field called household_id in the database which is sent along with the tips to the users. To make personalized tips one could use this Id to check if the specific household could improve for example their consumption or scheduling based on how the household has performed on these aspects before.

##7.6 Edge cases and error handling
We haven't made sure we have it for all the cases and errors. 

**Some suggestions:**
* Join Cossmunity - remove the button if user is already a member of the CoSSMunity
* If the user is not connected to the internet they will not be able to participate in any of the gamification aspects and there will be displayed error messages telling the user that they have no internet connection in place of the gamification panes. 

##7.7 Interface for achievements
Creating an interface for adding extra achievements will make it easier to implement new achievements as the users of the system begins to finish off the current achievements. But implementing this would not be an easy task because an achievement is something unique and is not easily implemented by information from a simple interface.
