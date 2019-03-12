Lab 2

### Introduction
Create an in class project (Lab 2) to transfer temperature and light sensors data to a social media and create a graph to display the data. Using the barometer to display the temperature and using light sensor to display the light. With the provided sensors we are able to activate the sensor via Arduino. And using Node Red to get the data from Arduino to post to social media and created a graph to display to the user.

### Objectives
The objective of this in class project (Lab 2) is to integrate Arduino and Node Red together. We used Node Red to post our data to a graph interface and posted the data from our two sensors onto Twitter (our social media).

###Approach/Method
The approach that we followed to complete our Lab 2 task were to integrate one of our sensor with Arudino. Afterward, we transfer the data we get from Arudino onto Node Red. On Node Red we created a Serial In Node, because it will provide us with the connection of our Arudino and Node Red via the plug in port. We then created a connection with two functions one for the get input and one to split the data. Splitting the data, one for Light and one for Temperature for the debug message. This will allow us to debug the flow in case of failure. We created an RBE which allow us to monitor the changes for our Light sensor data which is connected to the graph UI for user. The other connection is connected with the temperature graph UI. 