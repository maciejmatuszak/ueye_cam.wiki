This software is clone of [https://github.com/anqixu/ueye_cam](https://github.com/anqixu/ueye_cam) ros driver of IDS cameras.
Modification loosely based on https://github.com/ProjectArtemis/ueye_cam artemis_devel branch

Extra Features include:
 * In driver image rectification
 * External timestamp synchronisation (2 different methods)

# In driver image rectification
It uses OpenCV via opencv_bridge to do the rectification. 
Only one optional parameter is used:
camera_topic_rect - topic under which rectified image will be publish. default: "image_rect"

# External timestamp synchronisation (2 different methods)
There are 2 method supported, each has pros and cons.

1. sequence matching - this is based on [Camera Trigger](http://dev.px4.io/advanced-camera-trigger.html) proposed by px4 developers. In short number of time stamps and images is buffered and only published when sequence match is found. The assumption is that the timestamps and images sequence starts with 0 (trigger_commander node is used for this) and those are buffered until match is found then the image timestamp is overwritten and published
## Pros:
* It can deal with big delay (bigger than the frame rate interval). 
## Cons:
* If image frame is lost due to load, connection break or any other reason then image sequence start to lag behind timestamps and match wrong timestamp to image. I implemented algorithm that monitor the interval between and try to catch up but never get it to recover fully after missing image.

2. Real time constrain matching - I notice that in my case (pixhawk + odroid XU3 running Ubuntu 14.04) the timestamp always arrives earlier. Timestamp is small message and relatively fast to make from Pixhawk to Odroid where image is considerably bigger, require more processing and time to transfer via usb. Base on that I store only one image and timestamp. When the timestamp arrives the image pointer is cleared and when image arrives and timestamp exists I publish image with new timestamp. I detect if two timestamps arrive one after another and print warning to log. With 20Hz frame rate and considerable load running [ROVIO](https://github.com/ethz-asl/rovio) odometry and streaming I got 3 warnings over ~4 hours. ROVIO output was rock solid over this time.

## Pros:
 * It is simple
 * It naturally recovers after missing image as long as above assumption is valid
## Cons:
 * The assumption is based on hardware / software timing which may not hold true on all systems


# General notice / warnings
 * PX4 trigger enable service not replying
 * recent PX4 stack will not enable the trigger fully. [See this issue](https://github.com/PX4/Firmware/issues/5530)

TBC

