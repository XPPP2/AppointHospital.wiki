# Installation
To use the application, you need to download it, or using version control in IDEA or other IDE to pull the code.
<br>Firstly, you will need a local MySQL database, and you will need to use the .sql document to create table in your local database.
<br>Then, you need to run the HospitalApplication.java inside server file in your IDE, it will setup the server environment.
<br>And, you would need to open the vue file in terminal, type "npm install".
<br>After set up npm environment, open the vue file in terminal again, then type "npm dev run".
<br>Finally, open "http://localhost:8010/#/" on web.

***

# Use Instruction
## Normal User:
When firstly enter the WebApp, it will be the homepage:
<img width="1440" alt="截屏2023-11-25 15 07 03" src="https://github.com/XPPP2/AppointHospital/assets/117538004/ead35b28-3477-4e73-bdeb-33d55dddbe6b">
You could see, there are Normal User Login and Make Appointment.
<br>Please login before you making appointment.

### Login
Click the first Login at right upper conner, then go to the sign in page:
<img width="1440" alt="截屏2023-11-25 15 09 33" src="https://github.com/XPPP2/AppointHospital/assets/117538004/9924e152-bb15-4204-b38b-b941b24936e3">

Before you login, you can register first. Click the Register bottom then go to the register page:
<img width="1439" alt="截屏2023-11-25 15 10 23" src="https://github.com/XPPP2/AppointHospital/assets/117538004/2ea2fa3f-be99-4619-9adf-a007d8175b49">
Fill in your information then register, and go back to login.

<br>After you login, the upper right conner should be like this:
<br>
<img width="435" alt="截屏2023-11-25 15 11 06" src="https://github.com/XPPP2/AppointHospital/assets/117538004/9672f6d2-aa06-4200-8934-e352d64b7d6a">


### Make Appointment
Click "Make Appointment" on upper left conner, go to the appointment page:
<img width="1439" alt="截屏2023-11-25 15 12 37" src="https://github.com/XPPP2/AppointHospital/assets/117538004/bfc099bd-bdd8-408a-8a3f-cf92da69f124">

Fill in the information, then select department and doctor and date:
<img width="504" alt="截屏2023-11-25 16 48 45" src="https://github.com/XPPP2/AppointHospital/assets/117538004/b6f7c742-ad80-4485-b24b-3126b295da76">

If there are seats available, you will see the time period:
<img width="764" alt="截屏2023-11-25 16 49 32" src="https://github.com/XPPP2/AppointHospital/assets/117538004/9d3b5ffa-163b-4cd3-863b-fb1768baf286">
Then Click Appoint to make your appointment.

### Check Information
After login, you can click your name on upper right conner to access your personal page:

***


## Manager User:
Manager User share the same home page with Normal user, but they should login in different way to go to their spacial Manager Homepage.

### Login
Click the **second button** at right upper conner, then go to the sign in page:
<img width="1440" alt="截屏2023-11-25 15 07 03" src="https://github.com/XPPP2/AppointHospital/assets/117538004/ead35b28-3477-4e73-bdeb-33d55dddbe6b">

Then, you will come to the login page:
<img width="1440" alt="截屏2023-11-25 15 14 42" src="https://github.com/XPPP2/AppointHospital/assets/117538004/f48f8830-b602-4118-830d-b1e94277e9cd">

Use your Manager account to login, then there will be your homepage:
<img width="1440" alt="截屏2023-11-25 15 15 33" src="https://github.com/XPPP2/AppointHospital/assets/117538004/58a79fbb-9b1c-4ab0-990d-933c96a986e8">

### Manage Account
In the Manager page, you will be able to see the Member User account and manage the accounts.
<br>Click "Account" on the sidebar:
<img width="1439" alt="截屏2023-11-28 15 04 30" src="https://github.com/XPPP2/AppointHospital/assets/117538004/ccfd6add-8dff-4712-b0d8-3fe0dd149da3">
Then you will go to the Account Manage page.
<br>You can search by name and you can delete account.

### Manage Appointment
In the Manager page, you will be able to see the appointments and manage the appointments.
<br>Click "Appointment" on the sidebar:



### Manage Doctor
In the Manager page, you will be able to see the doctor and department information and manage their information.
<br>Click "Department" on the sidebar:
<img width="1436" alt="截屏2023-11-28 15 06 43" src="https://github.com/XPPP2/AppointHospital/assets/117538004/dedc7062-6ce8-4c69-9f33-e6d49a26d7ea">
Here is the departments.
<br>You can delete, search or modify, add new department:
<img width="669" alt="截屏2023-11-28 15 07 37" src="https://github.com/XPPP2/AppointHospital/assets/117538004/3df1c597-53e1-4330-9eb2-09282f200161">

<br>Click "Doctor" on the sidebar:



