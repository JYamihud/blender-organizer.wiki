# Welcome to Blender-Organizer's Wiki
Before we start. This article will dive very deep into how blender-organizer works. It became a massive beast over the years. So if you know a things that will explain you the design of the software. You welcome. If on the other hand you are looking at just a tutorial. You probably need to go to a [This Video](https://www.youtube.com/watch?v=AvlZfMsI0zg).

# Instalation
Let's talk a little bit about the installation process. Because a lot of people have a problem with it.

### How the installation works?
Organizer is a self installed software. There are plans to make a manager that you install ones and it will make Organizer instances for you. But at a current stage (as of 02/08/2020) the Organizer is something you need to install manually for each individual project.

Basically you get the folder from the this repository and run the main python file with a python.

### OS Support
There is not a lot of reasons that It wouldn't run on any system that has a python2 installed. And the developers team is working onto making the experience seamless on any platform.

BUT... Currently the stable run of the Organizer is tested only on Linux. And I advice to you it on Linux. We were able to run it on Windows but it's still quite buggy. And MacOS wasn't even tried yet.

### Installing using Terminal In Linux

If you want to install it using a terminal there are a lot of ways you can do about it. The simple way is using a git app.

`git clone https://github.com/JYamihud/blender-organizer`

if you don't have git you can install it using

`sudo apt-get install git`

### Installing graphically
Download the ZIP and unpack it.

### Configure Before Running
In order for you to have multiple projects organizer is build so you could Rename it's main file.
So don't be hesitant to rename the folder of the organizer to your project's name and rename the blender-organizer.py to your project name with ".py" in the end.
Try to avoid using space-bars, international or weird characters in the whole path to the organizer and in the name of the main file.

This will give you an ability to install multiple organizers and and tell your system basically that each one is a separate thing.

### Run
To run you need to open terminal in the folder of the organizer. Some file managers let you right-click and select "Open In Terminal" if you don't have an option navigate to the folder from the terminal. You can use "cd" to change folder.

`cd /home/username/pathtoorganizer/projectfolder/` _Note: that the path is an example. You will need to put your own path._

To actually run it you need python2. Some systems might not have it installed.
You can install it using:

`sudo apt-get install python2`

If you you have python2 installed and you are in the right folder do:

`python2 blender-organizer.py` _Note: that if you renamed blender-organizer.py to something else. Type that name you've called it instead._
### Trouble-Shooter
If you run the organizer and you see the Trouble-Shooter in the terminal. Probably you are missing some key python-modules on your system. It will explain you step by step how to install what's missing. 

_Example_

                                                                             
                    Blender-Organizer is just a python script. And in        
                    order to run it, particular python modules have to       
                    be installed. Since you see it, you miss some modules.   
                    For aditional help go to https://t.me/blenderorganizer   
                                                                             
              > BASIC MODULES                                                
              - GTK MODULES                                                  
                   ! gtk           ? Windows, Buttons, UI                    
                   ! pango         ? Text in the UI                          
                   ! cairo         ? Custom UI elements                      
                   ! glib          ? Time offsets for UI elements            
              > IMAGE MODULES                                                
                                                                             
                  Those modules usually the hardest to get right. They       
                  are for UI development. And most people don't do it.       
                                                                             
                  On Linux there are couple of way you can try:              
               sudo apt-get install build-essential gnome-devel  ? Official  
                  Or if still doesn't work. You probably need those 2        
               sudo add-apt-repository ppa:nrbrtx/python2-stuff  ? and then  
               sudo apt-get install python-gtk2                  ?           
                                                                                    
                                                                 
                                                                 

_Note: This feature could become outdated very quickly. If something doesn't work or problem proceeds even after installing the packages. We need to know. So contact us ether in Issues on git-hub or even better in the [Telegram Group.](https://t.me/blenderorganizer)_

