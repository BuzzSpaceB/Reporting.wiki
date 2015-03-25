The getThreadStats function imports the incoming information as a JSON object and converts this information into a simple 1D array for further processing within the function.

The getThreadStats function is yet to be unit tested but the required functionalities "Num", "MemCount" and "MaxDepth", depending on the action keyword input, should all work.

MaxDepth is calculated on the basis of the most frequently occurring authorID in the input array provided, and returns the count value of this authorID. The AveDepth functionality needs to be amended to count the number of all the authorID contribution values in the incoming array, and this will be used to divide the total number of contributors. The function, as it currently stands, should return a value, but it won’t be correct in terms of the average post depth.

