# Request for (20% to 30%) Changes

[Request for Changes in Requirement Document (1)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%204/ChangeRequest1.pdf)

[Request for Changes in Requirement Document (2)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%204/ChangeRequest2.pdf)

[Request for Changes in Requirement Document (3)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%204/ChangeRequest3.pdf)

[Request for Changes in Requirement Document (4)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%204/ChangeRequest4.pdf)

[Request for Changes in Requirement Document (5)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%204/ChangeRequest5.pdf)

# Finalize the Requirement Document

[Updated Requirement Document (RD)](https://github.com/bhavanvir/SENG-371/blob/main/Assignment%204/RD.pdf)


# Finalize the Architecture (Mental Model)
![](https://github.com/bhavanvir/SENG-371/blob/ee06e8e315a7aa249e6acd237a5b9f5af141c41e/Assignment%204/Final%20Mental%20diagram.jpg)

The system diagram displays the deployment of a new and altered feature, highlighted in red, as requested by clients. The operational, communication, and knowledge components are denoted by blue, purple, and green boxes, respectively. The security team holds access control over ERFM, and we provide ongoing support to ensure the system operates seamlessly. ERFM enables multimedia access and includes a queue option for both emergency and non-emergency situations, with a real-time messaging gateway providing patients with information on wait times and hospital ratings. Patients utilizing the service may input the number of individuals in the queue. The enhanced features of the system will display wait times for emergency and non-emergency access.

# Software Self Adaptation

In Assignment 1, it was written that one of the ways software self adaptation could be applied to this program is by adjusting the estimated wait time based on the queue and how many people are in it. This implies that the program self adapts according to the number of people in queue. This was implemented in our program by making the estimated wait time depend on the number of people. Each person in the queue adds a randomly generated number in a range (e.g. 10-30 minutes), and likewise, decreases accordingly when the queue reduces. The Math library in Python was used to generate the random numbers. The implementation can be seen in action by launching the website and clicking on the plus and minus buttons on a hospital pop-up.

# Maintain the development pipeline that supports Continuous Integration and Continuous Delivery (CI/CD)

# Implement the Application 100% 

We have fully completed the development of our application after 20% changes requested by the clients. These changes include: 

- Moving the location of the "🏠" (home) button to the bottom-right of the screen and applying a modern styling to it.
- Having the hospital information pop-up at the bottom-middle of the screen be close-able.
- Improving the algorithm used for calculating wait times and updating queue lengths.
- Making additional stylistic changes to the pop-up and general layout of the web page.

Please follow the steps outlined in the [README.md](https://github.com/bhavanvir/SENG-371/blob/main/README.md) file attached in the root of this repository to get the fully functional application running locally on your machine.


