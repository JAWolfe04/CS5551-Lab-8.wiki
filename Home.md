* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
* Create a mongoDB database on MongoDB Atlas
* Download source code, Library Management System, insert your connection string into the project
* Run the project to add a book to the system
* Confirm the changes on MongoDB Atlas

# Steps
### Create MongoDB Atlas Account
Simply navigate to https://www.mongodb.com/cloud/atlas and create an account  
![Create MongoDB Atlas Account](https://github.com/JAWolfe04/CS5551-Lab-8/blob/master/Documentation/Create%20MongoDB%20Atlas%20Account.png)

### Create MongoDB cluster
Click on "Build a New Cluster" and follow the prompts to create a cluster. When prompted to connect, select "Connect your Application" and record the Connection string for the next step.  
![Create Cluster](https://github.com/JAWolfe04/CS5551-Lab-8/blob/master/Documentation/Create%20Cluster.png)

### Download project and insert connection string
The code was downloaded from the class worksheet and run on WebStorm. The only change to the code that was required was to change the connection string to the string collected in the prior step and inserted into line 8 of the App.js file:
```javascript
mongoose.connect(<Connection String Here>)
```

### Run the Library Management System and add a book
To run the application, navigate to the project directory in the terminal and run "npm start". Then in the browser navigate to localhost:3000 to begin working in the App. Click the add button, fill in the text fields and click save to add a book to the system.  
![Create Book](https://github.com/JAWolfe04/CS5551-Lab-8/blob/master/Documentation/Create%20Book.png)
![Saved Book](https://github.com/JAWolfe04/CS5551-Lab-8/blob/master/Documentation/Saved%20Book.png)

### Confirm changes on MongoDB Atlas
Finally, navigate to the cluster and click collections. It will then display the contents of the collection.  
![Book on MongoDB Atlas](https://github.com/JAWolfe04/CS5551-Lab-8/blob/master/Documentation/Book%20on%20Mongo.png)

# Youtube Video
Jonathan's Video  
[![Video Demonstration](https://img.youtube.com/vi/rCUdjO49HiQ/0.jpg)](https://www.youtube.com/watch?v=rCUdjO49HiQ)

Bill's Video  
[![Video Demonstration](https://img.youtube.com/vi/yc1yXE9sFok/0.jpg)](https://www.youtube.com/watch?v=yc1yXE9sFok)

# References
No other references than the lecture ppt