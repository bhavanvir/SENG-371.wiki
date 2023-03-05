# Request for Changes in Requirement Document

[Request for Changes in Requirement Document (1)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%202/ChangeRequest1.pdf)

[Request for Changes in Requirement Document (2)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%202/ChangeRequest2.pdf)

# Updated Requirement Document (RD)

[Updated Requirement Document (RD)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%202/RD.pdf)

# Updated High-Level Architecture (Mental Model) 

Below you can find the updated high-level architecture we have developed for our application.

![https://github.com/bhavanvir/SENG-371/blob/338f57bfe1bfe9b4d4a967cccd765090646e05ad/Assignment%201/updated%20Mental%20diagram.jpg](https://github.com/bhavanvir/SENG-371/blob/338f57bfe1bfe9b4d4a967cccd765090646e05ad/Assignment%201/updated%20Mental%20diagram.jpg)

In the diagram above, the red text is the changed and new feature being deployed for the system as requested by the clients. The purple, green, and blue boxes indicate communication, knowledge and operational components, respectively. As the diagram suggests, the security holds access control over ERFM. We support and maintain the system for it to run smoothly. ERFM supports multimedia access and would display a queue option for emergency and non-emergency queues, providing potential patients with a real-time message gateway regarding the wait time and hospitals’ ratings. The patients in the hospital using the services can choose to submit an input regarding the number of people in queue. The developed features of the system would show the wait time for both emergency and non-emergency access.

# Continuous Integration and Continuous Delivery (CI/CD)

For Continuous Integration and Continuous Delivery, we have decided to use Github Actions. On Github, after choosing the repository, we chose Actions, and we created a new workflow. Because we are developing a python project using Django, we opted to use the Django workflow, and started configuring it. 
This workflow builds and tests a Django project, and every time we update our code and push the updated code to Github, it will automatically run tests that are implemented in the tests.py file. Below, the screenshot of the testcase we have implemented can be found. 

![https://github.com/bhavanvir/SENG-371/blob/main/Assignment%202/test_pass.png](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%202/test_pass.png)

In this code snippet, we try to check whether the title of our webpage matches our projects name. Our testcase fails as loading our website takes longer than the implicit waiting time. In the next milestone, we will aim to to keep the loading time for our website shorter, and make the testcase pass. 

This tool helps automate our testcases. Every time our project is updated, and push the changed code to Github, these tests will automatically run and test the changed code. 

Github Actions is better than other tools as it is easy to use even for those who have no experience with Continuous Integration and Continuous Deployment. It is also free to use, and there are many workflows to choose from for different kinds of projects. 

# Implement a Limited Functionality App 

Please follow the steps outlined in the 
[README.md](https://github.com/bhavanvir/SENG-371/blob/main/README.md) file attached in the root of this repository to get the limited functionality application running locally on your machine.
