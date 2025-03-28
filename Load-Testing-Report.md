### Load Testing Results

Our non-functional feature is to handle 20 concurrent users with handling 200 requests per minute.


### Test Conditions
* We used Apache JMeter to perform our load testing
* Number of threads (users): 20
* Ramp-up period (seconds): 0
* Loop Count: 1 time per user
* Duration: 60 seconds
* Total: 500 requests in total

### How to Run
1. Start Apache Jmeter
2. Open the loadTest.jmx file
3. Make sure the application is running
4. Press start to run the tests


### Results

Since our goal was 20 concurrent users and being able to handle a total of over 200 requests per minute, we have successfully reached our target by handling 20 users and a total of 500 requests per minute.


### API Requests Elapsed Time

Unit: milliseconds
- Minimum: 3
- 1st Quartile: 187.75
- Median: 321.5
- Mean: 504.934
- 3rd Quartile: 697.5
- Maximum: 3660

![image](https://github.com/user-attachments/assets/cab0570d-8f54-495c-863f-343e1a111bcd)

### API Requests Transferred Data

Unit: Bytes

- Minimum: 283
- 1st Quartile: 453
- Median: 480
- Mean: 506.952
- 3rd Quartile: 612
- Maximum: 650
- NA Values: 0

![image](https://github.com/user-attachments/assets/2ab8e96d-224e-43a4-b780-867aee538f8a)
