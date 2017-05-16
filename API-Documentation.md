# University Students API Documentation
## Introduction
Purpose of this API is to track students informations in Universities. 
In this API we have a post and a get method to add a student to our database and get the students in the database .

# GET /api/students
It returns all students without any parameter.
## Resource URL
http://ec2-52-59-206-211.eu-central-1.compute.amazonaws.com/api/students?format=json
## Resource Information
|  |  |
| ------------- | ------------- |
| Response Format | JSON |
| Requires Authentication | No |
## Parameters
None.
## Example Request
GET http://127.0.0.1:8000/api/students/
## Example Response
![Example Response](https://github.com/bounswe/bounswe2017group1/blob/master/pics/Screen%20Shot%202017-05-16%20at%2010.54.03%20AM.png)

# POST /api/students
It creates a new student with the given name, number, gpa, department and university. Then it saves it to the database.
## Resource URL
http://ec2-52-59-206-211.eu-central-1.compute.amazonaws.com/api/students?format=json
## Resource Information

|  |  |
| ------------- | ------------- |
| Response Format | JSON |
| Requires Authentication | No |

## Parameters
| Name | Required | Description | Example |
| ---- | ---- | ---- | ---- |
| name | yes | Full name of the Student| Ali Aslanalp |
| number | yes | Student number of the Student | 2008222324|
| gpa | yes | GPA of the Student | 2.8|
| department | yes | Department that the student pursues his/her degree | Computer Engineering |
| university | yes | University name that the student pursues his/her/degree | Bogazici University |

## Example Request
![Example Request](https://github.com/bounswe/bounswe2017group1/blob/master/pics/Screen%20Shot%202017-05-16%20at%2011.02.27%20AM.png?raw=true)

## Example Response
![Example Response](https://github.com/bounswe/bounswe2017group1/blob/master/pics/Screen%20Shot%202017-05-16%20at%2011.03.39%20AM.png?raw=true)