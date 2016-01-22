This document aims to describe the general cycle of a video in EZcast, from a backend point of view.
For each point a more detailed explanation is available below.

+ logs location for each steps

The video assets can originate from both classrooms and submitted videos.


# From the classrooms

* The teacher start the recording using the EZrecorder web interface.
* Camera and/or slides videos are recorded in classrooms and saved locally in the classroom ezrecorder. Local processing here ?
* The classroom recorder warns EZManager that the video assets are ready to be downloaded. 
    (Only at this point the manager is aware of the assets existence.)
* Assets are downloaded from the EZManager.
* See #Common

# From online submission

* The teacher submit a video on the EZManager web interface.
* See #Common

# Common

* The asset is created in EZmanager repository.
* EZManager sends the video the EZrecorder with some metadas
* ?? Comment prévenu que fini et le status ?
* 