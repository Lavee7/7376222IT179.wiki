Welcome to my first repository 7376222IT179!

This repository will exhibit the process of installing and creating first code in various MEAN stacks (Nodejs, Expressjs, Angularjs, MongoDB).

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/8856cb18-08bb-49d0-b4fb-5eb41027c84a)


# **Node(.js):** - the premier JavaScript web server.

i.Installing Nodejs from the web browser and setting up.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/41eebb50-f767-42a0-9060-dc77b695dd90)

ii.Open the command prompt and use commands **'node -v'** to know the version of nodejs installed and **'npm -v'** - to check the version of npm (dependencies for nodejs projects) installed.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/06f02226-d7b8-4631-b776-b7c9d7eaa9e9)

iii. Create a directory for nodejs named 1_nodejs and navigate to that directory.Create a file named index.js and write the given code, where we are going to do our first nodejs project code. To run the code -  open the terminal and execute 'node index.js' command.

iv. While running the code, it will return "Server running at http://127.0.0.1:3100/".

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/adfe137e-fdf7-40fd-8260-ae3f596d01dc)

v. To get the output, copy the url where the server is running and paste it in the browser.The output is shown below:

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/fb895215-ecec-4eab-994b-9a7c2468e683)

 **Hence, Successfully created my first nodejs project!!.**

# **Angular(.js)**


i. Create a directory named 2_angularjs and navigate to that in vscode terminal. Install angular by using 'npm install -g @angular/cli' command.

![ang 1](https://github.com/Lavee7/7376222IT179/assets/123220150/91f7d663-02e8-4b83-9d83-6881fab627e0)

ii. After installation, Use 'ng version' command to check the version of angular installed.

![ang2](https://github.com/Lavee7/7376222IT179/assets/123220150/c19a4c33-ebb1-44e3-97c4-3079f3390b01)

iii. Create a stylesheet dir by using 'ng new $dirname' command.

![ang3](https://github.com/Lavee7/7376222IT179/assets/123220150/5cb135f8-6d9b-4024-b522-9fe302d07be5)

iv. To create and build the Angular application - move to the dir $dirname and execute 'ng serve' (a command used to build and create Angular application). It will throw a localhost url.

![ang4](https://github.com/Lavee7/7376222IT179/assets/123220150/2c812ac0-eb49-469d-a554-77df1250af35)

v. copy and paste the url in the web browser to get the output as follows:

![ang5](https://github.com/Lavee7/7376222IT179/assets/123220150/93947891-f1ea-447f-b13b-a17a1c6c3bda)

**Thus, I have created my first Angular project!!**

# **Expressjs**

i. Create a new directory for expressjs and Navigate to the directory and execute the 'npm init' command which will initialize and setup a new project by creating a package.json file.
After initializing the project, install Express.js as a dependency using the 'npm install express --save' command.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/cebe7fc0-483a-4f5f-91ea-4762fe9f7dfa)

ii. Create a file named index.js and write the below code. Run the code using 'node index.js'command  in the terminal. It will show a message 'Example app listening at http://localhost:3000.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/c80c3677-059b-4365-90f1-46bda6a14a6c)

iii. Copy and paste the url (http://localhost:3000) restAPI in the browser to get the output (given below):

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/913705f7-6772-407f-9351-9281f94ffc16)

iv. We can edit the code according to us, to get various outputs corresponding to the rest API and URL.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/a00aee8a-02bb-4d7a-8022-983dfbb3dd2b)

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/867143fc-eb7d-43b9-8cde-a89f28ea3ba3)

Well, Expressjs project has been successfully created.

# **MongoDB**

i. Download MongoDB and MongoDB Compass from the web browser(https://www.mongodb.com/try/download/shell) and setting up.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/09921414-e9b0-4587-96dd-b4b9df7c6909)

ii. Create a database using 'use 7376222IT179($dbname)' command in the Mongosh terminal.

iii. We have successfully created a database. Inside the db, we create a collection named 'first_collection_7376222IT179' using 'db.createCollection("first_collection_7376222IT179");'command  to the database.

![MON3](https://github.com/Lavee7/7376222IT179/assets/123220150/361bf445-a154-4592-94dd-c21ea602d304)

iv. After creating the collection, Now we add data to the collection by using 'db.first_collection_7376222IT179.insertOne({name:"Lavanya D",Reg_number: "7376222IT179"});' command.
we can get all the data in the collection by using 'db.first_collection_7376222IT179.find();' command.

![mon 4](https://github.com/Lavee7/7376222IT179/assets/123220150/a59b4ec0-c8fa-4434-a73e-49fcdad11f50)

I have successfully created my first database collection in MongoDB.

# **Backend Code**
![bac2](https://github.com/Lavee7/7376222IT179/assets/123220150/fc6def0e-e8e9-4524-8eeb-8ba18761ebc5)

Now we are going to execute the backend code, for this create a directory named 'nodejs-express-mongodb' in the project dir.
i. Open the Terminal and execute 'npm init' to create a package.json file.

![bac1](https://github.com/Lavee7/7376222IT179/assets/123220150/ff3b0e7a-1bca-441a-9f79-3c0988f9c0d2)

ii.For this we need to install packages such as express, mongoose, cors by using the command ' npm install express mongoose cors --save' command.
iii. Create a file named 'server.js' inside the 'nodejs-express-mongodb' dir and write the following code. 

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/f72f7829-1229-473c-ae22-0657ef657310)

iv. Run the file using 'node server.js' command in the terminal. It will throw message as 'Server is running on port ${PORT}' .

![bac4](https://github.com/Lavee7/7376222IT179/assets/123220150/d86ad899-3258-4679-9519-50a3e2ab2596)

v. Open the browser, type 'localhost:{$POPRT}'. You will get the output as follows:

![bac5](https://github.com/Lavee7/7376222IT179/assets/123220150/25498b63-cc11-4ab3-bb7e-4d1ff50c68b8)

vi.Create the files as per the given hiearchy and the code for the corresponding files will be available at 'https://www.bezkoder.com/node-express-mongodb-crud-rest-api/'.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/19ced397-85df-43a5-ac18-63028af5b17b)

vii. Edit the server.js file with the below code.

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/489633db-ac3e-4397-b7ef-eaf3425d8f9d)

viii . After running the file we can get a message that 'Server is running on port 8080.
Connected to the database!' .

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/19df202f-7b4a-4089-9cbc-a1024a361c95)

## **POSTMAN**

i. Download postman from the url 'https://www.postman.com/downloads/' and install it.

Now we are going to get the database that alreadt exists in MongoDB.

ii. After successfull installation, open postman and navigate to 'my workspace', click the '+' icon in the top and in the GET action type the url 'localhost:8080' and hit Send. it will respond in the way below:

![pos1](https://github.com/Lavee7/7376222IT179/assets/123220150/c0c218af-f573-4da6-aec7-2dbba080591b)

iii.Now, we will add/post a new data to the database. change action from get to 'POST'. Below post, select 'raw' and select 'JSON'. Add the following json code. 

![image](https://github.com/Lavee7/7376222IT179/assets/123220150/1804abb4-152f-453c-bbae-70d482bb9e72)

iv. Hit the send icon to get the response as follows:

![pos2](https://github.com/Lavee7/7376222IT179/assets/123220150/db8266f9-dc2d-4c0a-a926-b0e0a5f593b8)

Then, got to MongoDB Compass, refresh the database to have the data in the window.

![pos3](https://github.com/Lavee7/7376222IT179/assets/123220150/be97bd7d-17d3-476a-9cb5-aec7585c00b4)

So, this is how i have started my MEAN stack journey.


















