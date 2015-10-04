Welcome to the Deal-Probability-Predictor wiki!

**The extraction.**
Two components have been developed to source the data we need for this research.

1. Open Deal Snapshot SQL [script](https://github.com/billzichos/Deal-Probability-Predictor/blob/master/DealProbabilityPredictor.sql).
2. Deal Status SQL [script](https://github.com/billzichos/Deal-Probability-Predictor/blob/master/Deal_Status.sql).

**The data.**

*Snapshot.*

Every 60 days we will take a snapshot of what the open deal pipeline looks like including the factors described in the README.  The end result is a private directory full of files named OpenDeals[yyyymmdd].csv that we will watch over time.  As the deals in these files close over time we will mark them as won or lost (the target variable).

So far we have collected the following files which are proprietary and cannot be made available to the public, but are listed so that the reader can get the picture.  Archive these files somewhere safe so we can reproduce our research later.

- OpenDeals20150508.csv
- OpenDeals20150601.csv
- OpenDeals20150804.csv
- OpenDeals20151001.csv

*Running Status.*

Every week we will overwrite a results.csv file that simply lists all deals (open or closed) and their statuses.  We will use this file to update the target variable in the snapshot files above with the latest information.

2. Develop a SQL script that produces simply the Deal Number and Status (the source of our target variable).
3. Develop an R script that updates the target variable in the OpenDeals*.csv files based on the latest information in the *results.csv* file generated in step 2.
4. When we think we have enough data to work with, combine the completed deals in all the OpenDeals*.csv files into a single accumulating *CompletedDeals.csv* file.
2. Create an [Outlook Calendar appointment](https://github.com/billzichos/Deal-Probability-Predictor/wiki/Outlook-Calendar-Appointments) for 180 days in the future, with a reminder to update the target variable on the records captured in step 1.
3. Develop a SQL generator that, 180 days later, will do the following:
    a. Remove any records from The Snapshot that are still open (they will get picked up in the future).
    b. Pull the statuses for each of the deals pulled in step 1.
4. When the time comes, execute the query and apply the results to The Snapshot.
5. Remove any records from The Snapshot that are still open (they will get picked up in the future).
6. Copy The Snapshot into an accumulating Deal file.
7. Repeat steps 1 through 6 every 90 days (every quarter).

**The training.**
It has not been determined which statistical approach would be used for this exercise.
The algorithm should produce a numerical output between 0 and 1 (a probability).
The statistical approach should work well with a mix of categorical and numeric features.

1. Split the Deal file - 70% training, 30% testing.
2. Run the training file through various statistical methods.

**The algorithm.**
The algorithm is tested against a test data set, which represents 30% of the file.
Satisfactory algorithms are applied to the operational system.