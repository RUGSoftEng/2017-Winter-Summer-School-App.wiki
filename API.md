#### Announcements
Retrieve a list of the latest announcements (by default 200)
```bash
GET http://localhost:8800/announcement/item[?count=<numberOfAnnouncements>]
```
The following requests require the user to be logged in:
Delete an announcement
```bash
DELETE http://localhost:8800/announcement/item?id=<announcementId>
```
Edit an announcement
```bash
PUT http://localhost:8800/announcement/item?id=<announcementId>&title=<newTitle>&description=<newDescription>
```
Add an announcement
```bash
POST http://localhost:8800/announcement/item?title=<title>&description=<description>
```
#### General information
Retrieve a list of the latest general information (by default 200)
```bash
GET http://localhost:8800/generalinfo/item[?count=<numberOfPost>]
```
The following requests require the user to be logged in:
Delete general information
```bash
DELETE http://localhost:8800/generalinfo/item?id=<announcementId>
```
Edit general information
```bash
PUT http://localhost:8800/generalinfo/item?id=<announcementId>&title=<newTitle>&description=<newDescription>
```
Add general information
```bash
POST http://localhost:8800/generalinfo/item?title=<title>&description=<description>
```
#### Schedule
Retrieve the events in a week. Passing a 0 for week represents the current week, whereas 1 would represent next week. Negative values are also possible to retrieve past events.
```bash
GET http://localhost:8800//calendar/event?week=<integer>
```

**Note:** The schedule returns events sorted by the days of the week specified. These weekdays are all given the format: `yyyy-MM-dd'T'HH:mm:ss.SSSZ` where the time is: `23:59:59 +0000`. Therefore, always interpret these dates with zero seconds from GMT (GMT+0) to avoid accidentally changing the day due to your time zone.

The following request requires the user to be logged in:
Add an event
```bash
POST http://localhost:8800//calendar/event?title=<title>&ssid=<schoolName>&date=<date>&startHour=<startingHour>&startMinute=<startingMinute>&endHour=<endingHour>&endMinute=<endingMinute>
```
#### Forum
Retrieve a list of the latest threads in the forum (by default 200)
```bash
GET http://localhost:8800/forum/item[?count=<numberOfPost>]
```
Create new thread
In the body of the post request there must be the fields: title,description,author,posterID
```bash
POST http://localhost:8800/forum/thread/item
```

Create new comment
In the body of the post request there must be the fields: threadID,commentID,author,posterID,text
```bash
POST http://localhost:8800/forum/comment/item
```
Edit thread
```bash
PUT http://localhost:8800/forum/thread/item?threadID=<id of the thread>&title=<new title>&description=<new description>
```
Edit comment
```bash
PUT http://localhost:8800/forum/comment/item?threadID=<id of the thread>&commentID=<commentID>&text=<edited text>
```
Delete thread
```bash
DELETE http://localhost:8800/forum/thread/item?threadID=<id of the thread>
```
Delete comment
```bash
DELETE http://localhost:8800/forum/comment/item?threadID=<id of the thread>&commentID=<comment id>
```

#### Login codes
Retrieve login codes
```bash
GET http://localhost:8800/loginCode?code=<someCode>
```
This get request will either return the ID of the school it is associated with, or return an HTTP 400 status code if the login code is not valid.

#### Tokens
Add a token
```bash
POST http://localhost:8800/token?id=<token>
```

#### Schools
Retrieve the starting and ending dates of a school
```bash
GET http://localhost:8800/school?id=<schoolid>
```
Schoolids can be found on the webinterface under options>manage schools>view. This get request return a JSON file of the entire document. You can access the properties "startDate" and "endDate" for the starting and ending dates of the corresponding school.