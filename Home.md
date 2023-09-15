# Project Plan - 461 Project wiki!
### Jira Board 
https://brickedjocks.atlassian.net/jira/software/projects/BJ/boards/1/backlog

## Team Members

### Jesus Hernandez

Jesushernandez61302@gmail.com

### Kiet Le 

Kietle24@utexas.edu

### Richard Pham

richardphamdq@gmail.com

### Claudio Medina

claudio98cm@utexas.edu

### Bryant Thai

Bryant.thai11@utexas.edu

## Sprint Velocity

We will be breaking the project up to be completed into 10 different sprints each lasting about 1 week. Each sprint will have 1-3 features assigned to it broken into smaller tasks. Essentially we estimate that our sprint velocity will be about 4 to 5 work items per sprint. Have at least 2 meetings each sprint to discuss progress/faults/errors/issues.


## Collaboration Tools

As a team, we are using a variety of different tools in order to collaborate effectively with one another including but not limited to :
* For Communication: Discord and SMS
* For Progress Management and Work Items: Jira 
* For software Version Management: Github



## Implementation Methodology
Our team will use the recommended software stack:

* Agile methodology
* Backend software = Python
* Front End Software = React.js + HTML + CSS
* Database = MongoDB
* Deployment = Heroku (tentative to change to a cloud provider)

## Sketches
### Login

For the login, the user will interact with the front end of our application where they will be able to create a new user, log in as an existing user, or reset their password if they have forgotten it. The information will be modified and used with the backend of our program before encrypting and storing in our MangoDB database.

<img width="643" alt="Login API diagram" src="https://github.com/461-Bricked-Jocks/461Project/assets/77861479/24b3966c-fed9-4b7f-8678-3eac4938fa6d">

For the management of the hardware sets, the user will be able to access a front end portal where they will be able to checkout hardware to use or check-in the hardware to return a certain set they are finished using. The backend will process the users requests and send the code/datasets to the hardware for it to be run, and return the output through the backend and to the frontend where the user can extract what they need.

![image](https://github.com/461-Bricked-Jocks/461Project/assets/70403005/caa7711d-ac62-40bb-9b67-b12985d2262b)

Project

For the management of the project, users will be able to see their existing projects, add new ones, delete old projects, and add/remove hardware associated with projects. The project information will be processed through the cloud server backend where it will then be passed into MongoDB for storage.

<img width="825" alt="Screen_Shot_2023-09-14_at_8 15 58_PM" src="https://github.com/461-Bricked-Jocks/461Project/assets/60265002/82978414-ec4a-4eb3-80dc-9b175c268bbb">

For the accessing of the datasets, the user will be able to see a list of datasets which they have the option to download. If they choose to download it will create a data request which is send to the backend through physionet.org which will return a dataset to the user.

![](https://cdn.discordapp.com/attachments/1149498427156205670/1152049934120521770/image.png)

