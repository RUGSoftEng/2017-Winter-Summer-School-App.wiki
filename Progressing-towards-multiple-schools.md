# Multiple schools
In the near future, our application should be capable of supporting multiple schools. This change will require the implementation of many new features, as well as the modification of a large part of our code. In this document, I will discuss how I think the new system should look and what changes are necessary. This document intends to serve as a personal reminder for the new architecture as I envision it. Furthermore, I will outline the order in which I will progress towards the new system.

## An overview: The new system
#### Coordinators
Every school should have a coordinator that is able to log in like in the current system. A coordinator should, however, be linked to a specific school. Once he is logged in, he will see the overview as in the current system. All the information contained on that page (announcements, schedule, etc) are, however, specific to the school that is associated with him. Similarly, the specific pages (lecturer-, announcement- and generalinfopage) will only contain information specific to that school. In the options section, the coordinator will only be able to see the 'Manage Forum' section.
Open questions: 
1. Should this coordinator be able to add, for example, lecturers for the course such that they can post announcements on their own? Should these lecturers also be able to add general information and more lecturers, or should they have separate rights? 
_ If you ask me, I would prefer not to have this option. This feature needlessly makes the system a lot more complex although it barely adds a lot of functionality. _

#### Admin
To configure the entire server there will have to be some administrator. This administrator can log in normally and should only be concerned with the option page. In the option page, the administrator will be able to perform the following actions:
* Add a school. This will require a name, (an id,) and a timeframe. This timeframe could be used to, for example, determine the days that should be displayed in the calendar.
* Add a coordinator. A coordinator will need log-in credentials, and the admin will need to select one of the added schools to associate this coordinator with.
* Add log-in codes. The admin should enter an 8 character long code and select one of the added schools to associate this key with.
* (Maybe) Add new administrators. This functionality is already built-in. The administrator will be able to add new users with the same rights as they have.

Open questions:
1. Should there be something such as global general information, or global announcements? These would work as follows: only an administrator is able to add or remove them, but they would be visible for every specific school.

#### Mobile application
The application will need to determine to what school the user is enrolled. This can be done upon validating the code that the user needs to enter. The server will then return the id that corresponds to a specific school in case the code was correct.

## Modifications to the current system TODO:
#### Modifications to our API

#### Modifications to the user interface

## Schedule
#### Part I: Access rights
The first task that I will set out to do is the introduction of access rights: distinguishing between admins and coordinators. I believe this task would be best to start with as doing this at a later stadium will require modifications to the previously written code. 
#### TODO: