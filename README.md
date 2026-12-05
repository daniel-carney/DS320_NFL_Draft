# DS320_NFL_Draft

OBTAINING DATA: We have found our data in the forms of a Kaggle dataset as well as the built in R package NFLReadr. Included in the repository are csv files for the data that we are integrating and querying from. 

RUNNING THE PROJECT: Initially you will have to download each of the files included in the repository(aside from the project proposal). Next you will open the "Queries.Rmd" file in RStudio. After installing all dependencies(see below for a list). After running the script the initial code chunk asks you to load the files. The first file you will be prompted to load is the "combined_data_2000-2023.csv". Next, you will need to load the "second_contracts.csv" file. Once these are loaded you can successfully run each of the code blocks in the Rscript and begin revealing our results such as best steals, best teams at drafting, and clean data sets.  

DEPENDENCIES: To run our queries we use four R packages: DBI, RSQLite, NFLReadr, and NFLreadr. Below is the chunk of code to load the packages; they may need to be installed if you have not previously worked with them. 
#Load the packages
library(DBI)
library(RSQLite)
library(readr)
library(nflreadr)

LIMITATIONS: In terms of our project there may be a few limitations in terms of determining how valuable a player is to their team. Each player is free to choose their own agents which can play a factor in terms of negotiating their contracts. Some players may encounter an injury while on their rookie contract which can negatively impact how much they are paid in the second contract. Since 2000 the NFL has experienced many salary cap changes, although we are normalizing to account for these types of situations it would be impossible to account for every internal change on a team by team basis. Aside from agents, leaguewide, and team changes players also may choose to take a smaller contract if they are remaining on or moving to a high performing teams and choosing to accept smaller contracts in hopes of being on successful teams. 
