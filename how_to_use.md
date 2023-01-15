# Server
## Start the server manually
```
$ cd 3dp_timelapse/web_app
$ bash server_run.sh
```

## start server with crontab (recommended)
```
$ crontab -e
```
write this definition and save
```
@reboot cd (full path of 3dp_timelapse)/web_app && bash (full path of 3dp_timelapse)/web_app/server_run.sh
```

# Client

## Connect
* Access the IP address of the server in your web browser
* Set a browser bookmark recommended
```
http://(server-ip-address):50000
```
## Menu
![image](https://user-images.githubusercontent.com/86136223/212543790-bb41188d-f1d4-40ab-a310-779d9a15f13a.png)
* Capture button
  * Page transition to Capture
* Video button
  * Page transition to Video
* Settings button
  * Page transition to Settings

## Capture
![image](https://user-images.githubusercontent.com/86136223/212543808-732274c7-c8a6-4aa4-b65e-8468a5db6bc8.png)
* Home Button (house icon)
  * Page transition to Menu
* Capture interval setting
  * Set frame capture interval
* Autostop timer
  * Set timer
  * to disable timer set 0 hour 0 min
* Autostop with no motion
  * Captureing stops when printing is complete and operation stops
  * This function does not work in environments where the camera constantly shakes
  * Operating specifications
    * Wait until the first motion is detected during preheat
    * Capture while printing
    * After printing is complete, stop when no-motion is detected three times in a row
* Start button
  * Start capture
* Stop button
  * Stop capture

## Video
![image](https://user-images.githubusercontent.com/86136223/212543938-6630a7d1-9ddd-441f-8f6a-f589da3d5e2a.png)
* Home Button (house icon)
  * Page transition to Menu
* Captured frames
  * Select a frame to work with
  * capture started date time (count of frames)
* Encode frame rate
  * Set encode framerate of mp4
* Encode button
  * Start encode mp4 with selected captured frames and settings
* Remove
  * Remove selected captured frames
  * Note: Can't get files back after remove
* Encoded videos
  * Select a videos to work with
* Download button
  * Download the selected video to browser's default directory
* Remove button
  * Remove selected video file
  * Note: Can't get files back after remove

## Settings
![image](https://user-images.githubusercontent.com/86136223/212543906-f96cc9c5-4634-419a-8a6c-5232127d2d82.png)
* Home Button (house icon)
  * Page transition to Menu
* Reset server button
  * Restart flask server
  * e.g. reset recognition of USB cameras

# Tips
## USB Camera
* Recommended spec.
  * manual focus
  * Wide angle (100 degrees or more)
  * Full-HD resolution
  * c.f. https://amazon.co.jp/dp/B08GPWHBVK/ (This url is as of January 15, 2023.)   
![image](https://user-images.githubusercontent.com/86136223/212547110-090e6e7c-c929-4315-ad7d-2f212585d386.png)


## Configuration of Flask
* 3dp_timelapse/web_app/web_ui/config.py
  * DEBUG
    * set debug mode of flask
  * FLASK_PORT
    * set port of flask server
## Configuration of application
* 3dp_timelapse/web_app/web_ui/param.json
  * camera_name
    * Set device name of usb camera
  * camera_width
    * Set camera picture width
  * camera_height"
    * Set camera picture height
  * camera_fps
    * Set camera capture fps
  * camera_format
    * Set camera capture format
  * capture_dir
    * Set saving directory of captured frames
    * If "{DEFAULT}" is set, `3dp_timelapse/web_app/captured/frames/` is used
  * capture_default_interval_sec
    * Set the initial interval value displayed on the capture screen
  * capture_autostop_no_motion_threshold_score
    * Set threshold for no-motion score
  * capture_autostop_no_motion_threshold_count
    * Set the number of times to judge as no-motion auto stop
  * capture_autostop_first_motion_threshold
    * Set threshold for first motion detection
  * video_dir
    * Set saving directory of encoded mp4 files
    * If "{DEFAULT}" is set, `3dp_timelapse/web_app/captured/videos/` is used
  * video_default_frame_rate
    * Set the initial fps value displayed on the video screen
