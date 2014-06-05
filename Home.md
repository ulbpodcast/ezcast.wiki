# Welcome to the EZcast wiki!

|Index|
:------:
|[Missions of EZcast](https://github.com/ulbpodcast/ezcast/wiki#missions-of-ezcast)|
|[5 entities](https://github.com/ulbpodcast/ezcast/wiki#ezcast-in-5-entities-)|
|[4 interfaces](https://github.com/ulbpodcast/ezcast/wiki#ezcast-in-4-web-interfaces)| 
|[Actors of the institution](https://github.com/ulbpodcast/ezcast/wiki#actors)|

EZcast - _pronounce 'Easy Cast'_ - is a web application that allows **lecturers or teachers** to **share media contents** with an audience.

The web application has to be [installed](https://github.com/ulbpodcast/ezcast/wiki/EZcast-installation-guide) by the institution on a server (it's a one-time operation), allowing the lecturers and teachers to **record and submit media files** easily from their favorite **web browser** without any installation. 
The targeted audience will then be able to access the recordings through a rich media player called **EZplayer**, in their web browser.

EZcast is composed of **5 distinct parts**, which are described [here below](https://github.com/ulbpodcast/ezcast/wiki#ezcast-in-5-entities-). It contains **[4 different web interfaces](https://github.com/ulbpodcast/ezcast/wiki#ezscast-in-4-web-interfaces)**. The EZcast solution is distributed under **2 git repositories** ( [EZcast](https://github.com/ulbpodcast/ezcast) and [EZrecorder](https://github.com/ulbpodcast/ezrecorder)).

The keyword of this project is "**Easy**" ! Since the beginning, we wanted a product that would be easy to use, but also easy to develop and to install. 

## Missions of EZCast 

* Create : Audio, camera and slide recording in classrooms (see [EZrecorder](https://github.com/ulbpodcast/ezrecorder))
* Upload: Hosting and processing of video files
* Share: Safe publication of your productions
* Extend: Watch your recordings in a rich media player 

## EZcast in 5 entities !

* EZrecorder: Allows a user (lecturer / teacher) to record his courses in a classroom via his web browser
* EZadmin : Allows an administrator to manage users, courses and classrooms for EZcast
* EZmanager : Allows a user (lecturer / teacher) to manage his recordings and to submit video files from his own computer
* EZrenderer : Handles the processing and re-encoding of the video
* EZplayer : Allows a user (lecturer / student / targeted audience) to access the videos via their web browser
 
## EZcast in 4 web interfaces

### EZrecorder

This web interface allows a user to launch an automated recording, handle the camera scenes and choose whether the recording should be private or public.

_EZrecorder recording form_
![EZrecorder recording form](http://ezcast.ulb.ac.be/screenshots/ezrecorder_form.png)

_EZrecorder recording control_
![EZrecorder main web interface](http://ezcast.ulb.ac.be/screenshots/ezrecorder.png)

***
### EZadmin

This web interface allows an administrator to handle users, create courses and manage classrooms.

_EZadmin web interface_
![EZadmin web interface](http://ezcast.ulb.ac.be/screenshots/ezadmin.png)

***
### EZmanager

This web interface allows a user (typically lecturer or teacher) to handle his recordings (stored in course albums), submit video files to the system and publish them to a specific audience.

_EZmanager web interface_
![EZmanager web interface](http://ezcast.ulb.ac.be/screenshots/ezmanager.png)

***
### EZplayer

This web interface allows a user (lecturer or student) to interact with the recordings. They can switch from camera to slide footage, annotate the videos, share them with other users, search for specific keywords, ...

_EZplayer web interface_
![EZplayer web interface](http://ezcast.ulb.ac.be/screenshots/ezplayer.png)

## Actors

The table below shows the relationship between the different actors of an institution and EZcast.

Actor of the institution  | Description
------------- | -------------
IT Department  | [Install EZcast](https://github.com/ulbpodcast/ezcast/wiki/EZcast-installation-guide) on a Apache-PHP-MySQL unix server (one-time operation)
IT Department | [Develop new features](https://github.com/ulbpodcast/ezcast/wiki/EZcast-developers-guide)
EZcast administrators | Create users and courses in EZadmin
Lecturers and teachers | Provide course content through EZmanager and EZrecorder using their web browser (no installation required)
Students and global audience | Access EZplayer via their web browser (no installation required)
