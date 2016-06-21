# example of overriding population file

*  First make a copy of the current config setup:
 * command: aaem copy -t <name of new folder in model/> <current model folder>
 * example: aaem copy -t Akutan_population model/m0.14.8_d0.14.4/ 
  * This would make the folder model/Akutan_population

* Next update data or config values 
 * example: replace or update the population file.
  * the file is model/Akutan_population/input_data/Akutan/population.csv
  * make sure the format is the same

* finally run the model for the new folder
 * command(all communities): aaem run <new folder>
 * command(specific communities): aaem run <new folder> <community 1> <community 2> ... <community n>
 * example: aaem run model/Akutan_population Akutan