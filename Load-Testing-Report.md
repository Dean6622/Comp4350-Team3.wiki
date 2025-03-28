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
2. Open the loadTest.jmx file (jmx file is in the root directory of our repository)
3. Make sure the application is running
4. Press start to run the tests

|Label             |# Samples|Average|Min |Max |Std. Dev.|Error %|Throughput|Received KB/sec|Sent KB/sec|Avg. Bytes|
|------------------|---------|-------|----|----|---------|-------|----------|---------------|-----------|----------|
|Edit Password     |20       |1320   |1315|1361|10.35    |0.000% |14.68429  |5.52           |4.57       |385.0     |
|Edit Password 2   |20       |1244   |1240|1250|2.73     |0.000% |15.49187  |5.82           |4.68       |385.0     |
|Login             |20       |668    |121 |1181|330.00   |0.000% |16.24695  |11.30          |4.51       |712.1     |
|Get User          |20       |693    |172 |1219|317.81   |0.000% |15.60062  |6.27           |6.52       |411.4     |
|get transactions  |20       |129    |121 |143 |6.67     |0.000% |97.08738  |71.50          |43.38      |754.1     |
|Add Transaction   |20       |974    |923 |1016|30.58    |0.000% |18.48429  |9.86           |11.73      |546.0     |
|Delete Transaction|20       |910    |851 |950 |27.39    |0.000% |19.96008  |7.54           |9.35       |387.0     |
|Edit transaction 1|20       |778    |217 |953 |280.59   |0.000% |19.30502  |10.18          |11.91      |540.0     |
|Edit transaction 2|20       |437    |226 |925 |301.99   |0.000% |11.46789  |5.93           |6.93       |529.1     |
|Get Reminders     |20       |583    |108 |809 |302.11   |0.000% |20.10050  |9.10           |8.92       |463.4     |
|Add reminder      |20       |256    |113 |798 |265.62   |0.000% |19.70443  |10.43          |12.21      |542.0     |
|Delete Reminder   |20       |136    |59  |731 |196.57   |0.000% |21.36752  |8.01           |9.94       |384.0     |
|Edit reminders 1  |20       |552    |114 |823 |316.00   |0.000% |20.18163  |10.56          |12.07      |536.0     |
|Edit reminders 2  |20       |283    |110 |784 |278.04   |0.000% |20.10050  |9.86           |11.54      |502.1     |
|Get Goals         |20       |185    |108 |809 |204.91   |0.000% |18.95735  |8.64           |8.34       |466.6     |
|Add Goals         |20       |554    |115 |828 |317.06   |0.000% |19.24928  |9.85           |11.83      |524.0     |
|Delete Goals      |20       |235    |61  |737 |276.10   |0.000% |20.36660  |7.56           |9.40       |380.0     |
|Edit goals 1      |20       |190    |112 |793 |197.65   |0.000% |19.64637  |10.00          |11.73      |521.0     |
|Edit goals 2      |20       |520    |109 |810 |326.18   |0.000% |19.53125  |9.76           |11.62      |511.6     |
|Get Tags          |20       |316    |115 |787 |290.31   |0.000% |19.01141  |7.80           |8.35       |420.1     |
|Add Tags          |20       |135    |57  |730 |195.61   |0.000% |19.30502  |8.84           |10.21      |469.0     |
|Delete Tags       |20       |75     |62  |82  |4.71     |0.000% |19.06578  |7.06           |8.78       |379.0     |
|Edit tags 1       |20       |385    |57  |745 |314.00   |0.000% |19.32367  |8.79           |9.84       |465.6     |
|Edit tags 2       |20       |131    |56  |666 |176.40   |0.000% |19.60784  |8.89           |9.96       |464.1     |
|Logout            |20       |9      |2   |22  |6.98     |0.000% |21.07482  |9.71           |9.33       |472.0     |
|TOTAL             |500      |468    |2   |1361|424.73   |0.000% |41.36676  |19.63          |20.48      |486.0     |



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
