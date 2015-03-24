#importThreadAppraisal
## incomplete 
The importThreadAppraisal Function gets a csv file as input from the exportThreadAppraisal function, the function then checks that the member and the appraisal are valid, calls assignAppraisalToPost for each field if valid and throws an exception if invalid.
The function i have implemented thus far requires you to run in on a server like Apache, I used usbwebserver
I implemented importThreadAppraisal which calls my helper functions parseData which parse the csv data and isValid which checks if the appraisal value are valid.

my functions work but i have to modify them using NodeJS.