# Request for Proposal (RFP)

# Requirement Document (RD)

[https://github.com/bhavanvir/SENG-371/blob/main/RD.pdf](https://github.com/bhavanvir/SENG-371/blob/main/RD.pdf)

[Requirements Document (RD)](https://github.com/bhavanvir/SENG-371/blob/main/RD.pdf)

# Software Self Adaptation
One method of applying self adaptation to our program Emergency Room Flow Manager (ERFM) is by ranking the hospitals based on how busy they are. The program will initially rank the hospitals based on distance, but as data on a hospital’s busyness comes in, the program will re-rank them accordingly. A hospital’s busyness can be identified based on how many people are in queue and the estimated wait time. The re-ranking will take into account how busy the hospitals are relative to each other. Distance is still an important factor for hospital visits, so it will still be taken into account when listing hospitals. This can be implemented by using a weighted ranking. This re-ranking should guide users to less busier hospitals which should mean less people in queue and less time to wait.

# Architecture

# UI

Using the Balsamiq Prototyping tool, we have developed 5 Low fidelity prototypes that are displayed below. 

#### Home Page 

![](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%201/Home%20Page.png)

#### Hospital Popup

![](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%201/Hospital%20Popup.png)

#### Historic Data

![](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%201/Historic%20Data.png)

#### Historic Data Expanded

![](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%201/Historic%20Data%20Expanded.png)

#### Update Queue Information

![](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%201/Update%20Queue%20Information.png)

# Software Source Code

For developing a software for the Emergency Room Flow Manager Project, We will be interacting with Django. <br>
Django is a high-level Python web framework, and we will use it to build our website.



