# Multiple schools
In the near future, our application should be capable of supporting multiple schools. This change will require the implementation of many new features, as well as the modification of a large part of our code. In this document, I will discuss how I think the new system should look and what changes are necessary. This document intends to serve as a personal reminder for the new architecture as I envision it. Furthermore, I will outline the order in which I will progress towards the new system.

## An overview: The new system
#### Coordinators
Every school should have a coordinator that is able to log in like in the current system. A coordinator should, however, be linked to a specific school. Once he is logged in, he will see the overview as in the current system. All the information contained on that page (announcements, schedule, etc) are, however, specific to the school that is associated with him. Similarly, the specific pages (lecturer-, announcement- and generalinfopage) will only contain information specific to that school. In the options section, the coordinator will only be able to see the 'Manage Forum' section.
Open questions: 
1. Should this coordinator be able to add, for example, lecturers for the course such that they can post announcements on their own? Should these lecturers also be able to add general information and more lecturers, or should they have separate rights? 
_ If you ask me, I would prefer not to have this option. This feature needlessly makes the system a lot more complex although it barely adds a lot of functionality. _

#### Admin
To configure the entire server there will have to be some administrator. This administrator can log in normally and should only be concerned with the options page. In the options page, the administrator will be able to perform the following actions:
* Add a school. This will require a name, (an id,) and a timeframe. This timeframe could be used to, for example, determine the days that should be displayed in the calendar.
* Add a coordinator. A coordinator will need log-in credentials, and the admin will need to select one of the added schools to associate this coordinator with.
* Add log-in codes. The admin should enter an 8 character long code and select one of the added schools to associate this key with.
* (Maybe) Add new administrators. This functionality is already built-in. The administrator will be able to add new users with the same rights as they have.

Open questions:
1. Should there be something such as global general information, or global announcements? These would work as follows: only an administrator is able to add or remove them, but they would be visible for every specific school.
2. Can we have multiple login codes for a single school?

#### Mobile application
The application will need to determine to what school the user is enrolled. This can be done upon validating the code that the user needs to enter. The server will then return the id that corresponds to a specific school in case the code was correct.

## Modifications to the current system TODO:
#### Modifications to our API
All `GET` requests will now need an extra parameter `schoolid` which specifies for which school we would like to retrieve data. The same holds for `POST` request, the other `PUT` and `DELETE` requests will not require a `schooldid` as they can simply perform the required actions using only the item identifier.

The API for retrieving login code needs to be revamped. Not only does it currently impose a security flaw, it will also need to be changed to support multiple schools. Currently, a `GET` request will return a list of login codes. This request should only be possible internal to the server, but not from external users (such as the mobile application). Instead, we should make a new API call available that takes in a login code as an argument and returns an error code if the login code was invalid otherwise it should return to which school this login code corresponds.

#### Modifications to the user interface
The general overview tab will become obsolete for administrators. Either, we will have to automatically route admins to the options page, or create a new page which would somehow present a useful overview to admins (or, if we would allow global information as previously proposed we could leave it as it is).

The overview page will now need to be specific to the school that is associated with the user that is logged in. The general layout would, however, not change.

The options page will have several sections hidden depending on whether the user is a coordinator or admin.

#### Modifications to our database
To support multiple schools, we would somehow have to properly order the distinction between the school in our database. Since MongoDB is a non-relational database, one way of storing the information would be in a very object-like fashion:
The main document would contain all the schools. Here, a school would have an array of announcements, scheduled events, etc.

An other option would be to keep the database as it is right now but introduce an extra field for announcements and such which would contain the id of the school.

The advantages and disadvantages of both options have yet to be explored.

## Schedule
#### Part I: Access rights
The first task that I will set out to do is the introduction of access rights: distinguishing between admins and coordinators. I believe this task would be best to start with as doing this at a later stadium will require modifications to the previously written code. 
#### TODO: