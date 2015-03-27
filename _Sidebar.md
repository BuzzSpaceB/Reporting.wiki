# GetThreadAppraisal

## Incomplete

Debugging Callback Function.

### function(setOfPosts, setOfMembers, setOfAppraisals, actionKeyword, callback)

The getThreadAppraisal Function Receives parameters which are 3 json object and 1 actionKeyword. Depending on the actionKeyword performs certain calculations and return results.

 * @param  setOfPosts -     Type JSONObject a set of posts returned by the Threads.queryThread function.
 * @param  setOfMembers -   Type JSONObject a set of members returned by the Threads.queryThread function.
 * @param  setOfAppraisals -Type JSONObject a set of appraisals returned by the Threads.queryThread function.
 * @param  actionKeyword -  Type String determining the result of the function.
 * @returns depending on the actionKeyword returns jsonObject, integer or double value.

Local copy of the set of posts, the set of members, the set of appraisals and the set of action keyword are created to keep copies of the parameters received.


 *  @variable dataSet -    Array containing objects created using the  member-appraisal-post combination.
 *  @variable tmpObject -  Object used to insert the  member-appraisal-post combination into the data set.
 *  @variable tmpAppraisalObject-  Object used to get appraisal value for each member
 *  @variable tmpPostObject- Object used to get post value for each member

There is a for loop to loop through the set of posts, the set of members, the set of appraisals in order to create data set containing entry for each valid member-appraisal-post combination. After the dataset is created it is then pushed into the array "dataset".

A Switch statement result returned upon each of the action keywords: ALL, SUM, AVG, MAX, MIN and NUM.
* ALL - Returns a callback function of the dataset as a json object.
* SUM - Returns a callback function to a call of the helper function sum(dataset).
* AVG - Returns a callback function to a call of the helper function average(dataset).
* MAX - Returns a callback function to a call of the helper function maximum(dataset).
* MIN - Returns a callback function to a call of the helper function minimum(dataset).
* NUM - Returns a callback function to a call of the helper function nonEmpty(dataset).

### function sum(dataSet)
 Helper Function For Case: "Sum"

 The sum of all appraisal values for the entries in the data set that was created.
 
 * @param  dataSet - Array containing objects created using the  member-appraisal-post combination.
 * @returns  The sum of all appraisal values for the entries in the data set that was created.

 *  @variable sum - Stores the sum value

For loop iteration through the dataset from the beginning to the end then it Adds the current dataset element appraisal value to variable sum.

Return the sum which is stored in the variable sum.

### function average(dataSet)
 Helper Function For Case: "Avg"

The average of all appraisal values for the entries in the data set that was created.

 * @param  dataSet - Array containing objects created using the  member-appraisal-post combination.
 * @returns  The average of all appraisal values for the entries in the data set that was created.

 *  @variable sum- Stores the sum value.
 *  @variable number -Variable that stores the size of the dataset.

For loop iteration through the dataset from the beginning to the end then it Add the current dataset element appraisal value to variable sum.

Return the average which is the sum divided by the number.

### function minimum(dataSet)
 Helper Function For Case: "MIN"

The minimum of all appraisal values for the entries in the data set that was created.

 * @param  dataSet - Array containing objects created using the  member-appraisal-post combination.
 * @returns  The minimum of all appraisal values for the entries in the data set that was created.

 *  @variable min - Variable that stores the minimum value.

For loop iteration through the dataset from the beginning to the end then If the current element is less than the value saved in min then enter if and Assign the current dataset element appraisal value to variable min.

Return the variable min.

### function maximum(dataSet)
 Helper Function For Case: "Max"

The maximum of all appraisal values for the entries in the data set that was created.

 * @param  dataSet - Array containing objects created using the  member-appraisal-post combination.
 * @returns  The maximum of all appraisal values for the entries in the data set that was created.

 *  @variable max - Variable that stores the maximum value.

For loop iteration through the dataset from the beginning to the end then If the current element is greater than the value saved in max then enter if and Assign the current dataset element appraisal value to variable max.

Return the variable max.

### function nonEmpty(dataSet)
 Helper Function For Case: "Num"

A count of all non-empty appraisal values for the entries in the data set that was created.

 * @param  dataSet - Array containing objects created using the  member-appraisal-post combination.
 * @returns  A count of all non-empty appraisal values for the entries in the data set that was created.

 *  @variable count - Variable that stores the number of element that are not empty.

For loop iteration through the dataset from the beginning to the end then If the current element is not null then enter if statement and Increment the count.

Return the variable count.