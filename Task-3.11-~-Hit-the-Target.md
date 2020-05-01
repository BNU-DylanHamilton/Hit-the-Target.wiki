# Task 3.11 ~ Hit the Target

## Program Implementation
![image](https://user-images.githubusercontent.com/60743070/80783965-66c66780-8b73-11ea-8079-584d6b5b3e17.png)
![image](https://user-images.githubusercontent.com/60743070/80784029-88bfea00-8b73-11ea-8983-a172a93461fd.png)
![image](https://user-images.githubusercontent.com/60743070/80784170-071c8c00-8b74-11ea-8950-4b142c244417.png)

## Software Testing
| Test               | Data              | Expected                                                                                                                                                                   | Actual                                                                               | Comment           |
|--------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|-------------------|
| 'Start' button     | 1250 milliseconds | The timer should start ticking and every 1.25 seconds  the target should move to a new position                                                                            | The timer starts and the target moves with the correct time interval                 | Works as expected |
| 'Stop' button      | N/A               | The timer should stop ticking and the target should stop moving                                                                                                            | The timer stops and the target stops moving                                          | Works as expected |
| Missed Target      | N/A               | When the user misses the target it should display a  message box saying you have missed the target, this  should also stop the timer.                                      | The message box shows up with the correct  message and the timer stops ticking       | Works as expected |
| Hit target         | N/A               | When the user hits the target it should display a  message box letting them know how many pixels they were away from hitting the centre and it should also stop the timer. | The message box comes up showing the correct information and the timer stops ticking | Works as expected |
| Hit target  points | 2 points          | When the target is hit, it should add 2 points onto the  scoreboard                                                                                                        | 2 points were added onto the score once the  target was hit                          | Works as expected |