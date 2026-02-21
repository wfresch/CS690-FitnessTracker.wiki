# Architecture

## High Level
At a high level, the following diagram shows the different parts of our application.  These pieces include:
* End-users will interact with a console interface.
* The console interface will use the business logic of our code base to add, modify, or remove records from storage.
* Behind the scenes, the storage for this app is merely just a series of files, but that can change in the future.
* There is also a Reporting piece interacts with both the user interface and our business logic to gather and display workout stats.

### Diagram
<kbd><img alt="Architecture_High_Level" src="https://github.com/user-attachments/assets/94f1470a-179d-41e4-8f42-3bd8a87be4c4" /></kbd>

## Interface 
The interface uses a classic MVC (Model-View-Controller) pattern.  Since this specific software is a console application, a keyboard will be used to execute commands, and those commands will a) interact with our data model and b) be used to display info back to the user.

### Diagram
<kbd><img alt="Architecture_Low_Level" src="https://github.com/user-attachments/assets/2fabd0eb-70a2-4c7e-9a85-166913c47f57" /></kbd>


