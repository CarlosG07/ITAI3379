# ITAI3379
Final Project Portfolio for ITAI 3379 Robotics

PiCar-X Hide-and-Seek Robot

Project Description

This project uses a SunFounder PiCar-X robot powered by a Raspberry Pi to demonstrate an interactive hide-and-seek activity. The robot uses its camera and computer vision to search for red-colored objects.

While searching, the camera automatically moves from left to right to scan the surrounding area. When the camera detects a red object, the robot stops the background music and announces, “Found you!”

The project combines Python programming, camera tracking, color detection, audio playback, and live video streaming to create an interactive robotic system.

Hardware Used

* SunFounder PiCar-X Robot
* Raspberry Pi
* PiCar-X Camera
* Camera Servo Motors
* Robot HAT Speaker

Software and Libraries Used

* Python 3
* SunFounder PiCar-X Library
* Vilib Camera Library
* Espeak (Voice Announcements)
* MP3 Music Playback Library

How to Run the Project

1. Connect to the Raspberry Pi

Open Windows PowerShell and connect to the Raspberry Pi using SSH:

ssh user04@10.29.200.80

2. Open the Project Folder

Navigate to the PiCar-X examples directory:

cd ~/picar-x/example

3. Run the Hide-and-Seek Program

Start the Python program:

sudo python3 hide_seek.py

The sudo command provides the permissions needed to access the Raspberry Pi hardware and connected components.

4. View the Live Camera Stream

Open a web browser and enter:

http://10.29.200.80:9000/mjpg

If the Raspberry Pi has a different IP address, replace the example address with the correct one.

5. Stop the Program

To stop the program, press:

Ctrl + C

This stops the Python program, camera movement, and background music.

How to Edit the Code

To make changes to the Python program, open the project directory:

cd ~/picar-x/example

Open the Python file using the Nano text editor:

nano hide_seek.py

To save your changes:

1. Press Ctrl + O.
2. Press Enter.
3. Press Ctrl + X.

Run the program again to test your changes:

sudo python3 hide_seek.py

Music Setup

The project uses an MP3 audio file named search_music.mp3.

Place the music file in the following directory:

/home/user04/picar-x/musics/search_music.mp3

If the music folder does not exist, create it using:

mkdir -p ~/picar-x/musics

The background music plays while the robot searches for the target. When a red object is detected, the music stops and the robot announces that it has found the object.

Project Features

* Automatic Camera Searching: Camera moves left and right while scanning the environment.
* Red Object Detection: Uses the camera and computer vision to identify red-colored objects.
* Voice Announcements: Uses Espeak to announce “Found you!” when a target is detected.
* Background Music: Plays an MP3 file during the searching process.
* Live Camera Streaming: Allows users to view the camera through a web browser.
* Camera Tracking: Uses camera movement to follow or track detected objects.

Project Limitations

This version focuses on camera searching and object detection rather than autonomous driving.

* Keyboard controls are not included.
* Automatic wheel movement is not included.
* The wheels remain stopped while the camera searches.
* The ultrasonic sensor is not required for this version.

What I Learned

Through this project, I gained practical experience using Python to control and program a Raspberry Pi robot. I learned how to combine camera movement, color detection, voice announcements, and background music into one program.

I also gained experience connecting to the Raspberry Pi through Windows PowerShell using SSH, navigating project directories, editing Python files, and running programs through terminal commands.

This project helped me better understand how hardware and software work together in robotics and how computer vision can be used to create interactive robotic applications.

Conclusion

The PiCar-X Hide-and-Seek Robot demonstrates how a small robotic platform can use computer vision and Python programming to perform an interactive task. By combining red object detection, camera movement, audio playback, and voice announcements, the project creates a simple hide-and-seek experience.

Overall, this project strengthened my understanding of robotics, Raspberry Pi programming, and the practical use of AI-related technologies in autonomous systems.
