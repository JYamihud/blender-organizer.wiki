# Welcome to Blender-Organizer's Wiki
Before we start. This article will dive very deep into how blender-organizer works. It became a massive beast over the years. So if you know a things that will explain you the design of the software. You welcome. If on the other hand you are looking at just a tutorial. You probably need to go to a [This Video](https://www.youtube.com/watch?v=AvlZfMsI0zg).

# Installation
Let's talk a little bit about the installation process. Because a lot of people have a problem with it.

### How the installation works?
Blender-Organizer is not a software that you install. It's a collection of files and python scripts that you run using a python interpreter. 
Basically you get the folder from the this repository and run the main python file with a python.

### Linux, Mac, Windows?
There is not a lot of reasons that It wouldn't run on any system that has a python2 and gtk installed. 

**BUT...**

Blender-Organizer was originally a tiny project to help organize one movie. And since the production was done all on Linux. Organizer's code has bits and peaces that make it very buggy on other operating systems. And some features do not even work. 
As of a current version (02/08/2020 Version 4.69).

_If you want to contribute your own solutions, or testing ground for cross-platform support please do such. You can talk to me and our team of developers / enthusiasts on our [Telegram Group.](https://t.me/blenderorganizer)_

### Installing on a Virtual Machine or Windows Subsystem For Linux

There been attempts to _cheat_ the installation of the organizer. And make it work on Windows using Virtual  Machines or Windows Subsystem For Linux and it's not really the best option. This approach makes it very hard to pair Blender with the Organizer to do any meaningful work. And on some VMs Blender refuses to run properly or in a reasonable frame-rate. 

If you are a Windows user the best option you have for the moment to run it properly is to make a dual-boot. With which you should be careful. If you do it wrong, you will delete Windows. I don't feel like deleting Windows is a disaster. I think it's WIN. But your data. Files, projects, Music, Films. If you are storing it on the disk C ( I guess it's the main one, I'm not an expert on Windows ) it's gonna be gone.

### Installing using Terminal In Linux

If you want to install it using a terminal there are a lot of ways you can do about it. The simple way is using a git app.

`git clone https://github.com/JYamihud/blender-organizer`

If you don't have git you can install it using

`sudo apt-get install git`

### Installing graphically
Download the ZIP and unpack it.
!!! ExampleDownloadZip.jpg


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

!!! ExampleTroubleShooter.jpg
                                                                 

_Note: This feature could become outdated very quickly. If something doesn't work or problem proceeds even after installing the packages. We need to know. So contact us ether in Issues on git-hub or even better in the [Telegram Group.](https://t.me/blenderorganizer)_

### Snapping Organizer To Menu

!!! ExampleSnappingOnUnityDesktop.jpg

Okay the organizer is running and everything is good. But you don't like that you need to open a terminal every time you want to use it. On Ubuntu 16.04 (One I use currently) on the Unity Desktop environment you could just select Lock To Launcher by clicking on the app icon with the right mouse button. And it would do the job for you.

Unfortunately most newer desktop environments do not have something like this in their features. Gnome is a very good example of this. If the software is not configured properly it will not do it for you.

So I gonna quickly make a tutorial of how to configure a software to the software menu, or the favorites tab. And it's not only for organizer. You can do anything like this. Any file basically can be run as a software. You could put your favorite movie into your favorite tab on Gnome using it. And it will just work.

**Step 1. We need to find where .desktop files are stored.**

On my system the configuration files (.desktop) are stored at

`/home/username/.local/share/applications/`  _Note: /home/username is your Home directory and username is your username. Also folders with . in the beginning like .local , .config, .somethingelse are concidered hidden. You need to go to View > Show Hidden Files or something similar to see them._

Also keep in mind that on your Distribution or your particular Desktop Environment the location of this folder can be something else. But if you explore for a bit you will find it. It's hard to mistaken it for something else.

!!! ExampleDotDesktop.jpg

You will see there a bunch of files all ending by .desktop. And if you try double clicking the file it will ether open some kind a program. Or tell you something like `The application launcher “File.desktop” has not been marked as trusted. If you do not know the source of this file, launching it may be unsafe.`
That means you found the folder.

**Step 2. Create a new .desktop file**

Let's open one with gedit and see what's inside. 

    [Desktop Entry]
    Encoding=UTF-8
    Version=1.0
    Type=Application
    Name=Blender Organizer
    Icon=blender-organizer
    Path=/home/username/Desktop/blender-organizer-master
    Exec=python blender-organizer.py
    StartupNotify=false
    StartupWMClass=Blender-organizer.py
    OnlyShowIn=Unity;
    X-UnityGenerated=true

Okay so it's basically just a text file describing the program and how to run it.
We going to start our own .desktop file by a simple file-type. So the launcher or software menu will know that it's infect a .desktop file. So let's create a new file and type in..

`[Desktop Entry]`

Now let's make it clear ( in case we gonna use international or weird symbols ) that the file is should be read as a UTF-8 file.

`Encoding=UTF-8`

Now you maybe already understood that we going to copy the whole file. And change a couple of things. _BTW do not copy from this page. I had to fight the the git hub syntax to make it show up as a code for a whole thing. Better copy from the one in the folder. Or copy line by line._

What we care about are `Name=`, `Icon=`, `Path=`, `Exec=` and we want to delete the `OnlyShowIn=Unity;` because if you are using Unity you probably will not need to do this to begin with.

At `Name=` put the name of your desire, project. Name of the favorite movie.

At `Icon=` put a path to a .png image that will be the icon in the search menu. 

At `Path=` put the folder where the file is. Your project folder. The folder where you store your favorite movie.

At `Exec=` put the command you type in terminal to start your file. `python2 blender-organizer.py` , `vlc ImNotEvenHuman.mp4`

And then save it into the folder you found with a .desktop in the end. And search for it in your application menu.

_If it doesn't work contact me in the [Telegram Group.](https://t.me/blenderorganizer)_

# Layout or Blender-Organizer

Now since we installed it and it runs perfectly fine. Let's look at software it self. This maybe will be the only thing that you will need to know to start using it. But most people keep asking me how it works. Alright then. I'll explain.

### Folders and Files of the Blender-Organizer

You can think of Blender-Organizer as a fancy file-manager, fancy text-editor and a fancy calendar app. But all designed to do one movie project with Blender.

You can see folders like: `ast` `dev` `rnd` `pln` `mus` `py_data` _some of them will appear only after you start the organizer._


Let's go over them.

`ast` is a folder that will contain your finished assets. If we go inside we can see `chr` `veh` `loc` `obj` that stand for Characters, Vehicles, Locations and Objects. Or as of lately Other. The assets in those sub-folders will be stored as .blend files. And the textures and everything are story in a different place. 

`dev` is this different place. Dev stands for Development. It also contains the `chr` `veh` `loc` `obj` sub-folders as `ast` . But inside of them there are no .blend files. But folders with the names of our assets.

Let's have a `Johny` as our main character for this project. In `/ast/chr` you will find `Johny.blend` in `/dev/chr` you will find a folder named `Johny`. Let's look inside the folder. First of all you will see are all the blend files from the Johny's development. It could be like 1 file. But it could be all the different stages. Modeling.blend, Texturing.blend, Rigging.blend etc. 

Also in the same folder you will fins 3 other folders. `reference` `renders` and `tex` for References, Renders and Textures. _The `tex` one is such a lol._ And also you will find `asset.progress` and if the asset was configured also `autolink.data` .

`asset.progress` is a file of the Organizer's checklist.

`autolink.data` is a file that contains information about Collection and Rig for the automatic linking present in the organizer.

We gonna look at them in more detail later. But know for now that all files that Blender-Organizer uses are user readable. Every data file is a text file. Apart from Images, Blend files and an Empty ODT file. Everything could be edited using simple text editor. 

`rnd` is a folder that's going to contain your scenes. Also if you go into it you will find a `sequence.blend` file. If you didn't know Blender is also a good video editor. So why not use it instead of tying the organizer to some other software too.

`pln` stands for Planning. Basically put there versions of the script and things to help you organize the writing process. If you enter it you might find a file `main.bos`. It's a file that stores data from the Story-Editor. It contains the entire script. All the drafts. Every marking of shot, item... But we will talk about it later.

`mus` is a place holder folder to put the sound-effects and music stuff. Maybe in future Blender-Organizer will have an organization protocol for it. But not currently. 

`py_data` contains everything that makes Blender-Organizer work. Icons, Parts of code, New files. To see a deep dive into this folder you need to look at the Help For Developers.

In the main folder you can also find files like 

`history.data` which is a record of everything you do in the organizer.

`update_info.data` which is a list of updates. 

`schedule.data` which is a list of your scheduled tasks. 

`project.progress` which is the Main Checklist.  

`project.data` which contains name of the Project, Director and Status ( from the very first version )

`percentage_hystory.data` which contains a daily record of percentages used for the analytics. 

`LICENSE` contains your rights.

`MAIN_FILE` auto generated on each launch. Contains the name of the main file. ( BECAUSE RENAME IT ) It's so updates will work.

And sometimes you might see `highscores.snake`. Please don't tell anybody. 


### UI Layout

!!! ExampleAnalytics.jpg

So let's look a the Analytics window first. Because it's the one you start the Blender-Organizer with. If you have a fresh install you probably have in the Schedules box a few already scheduled things. They are highlighted in Blue because they are not actually for today. But for the current day what ever it might be. 

_A hack to make it work is to schedule something to 30/07/1997. My birthday._

There are there as a little tutorial /  reminder so you would not forget to setup the organizer in the Analytics window. First of all you need to make the Blender-Organizer know what is the deadline. So you would know if you are making the project in time or not.

You can see on the image above in Bright Green "Deadline Settings". It's the start and end dates for the project. The performance value in the center is comparing percentage of the time passed to the percentage of the project done. If you below 100% performance it means you are not doing well. And you need to speed up or extend the Deadline.

Now the green and red line graph is the Performance graph during the duration of the project. In the example given you can see that I was not doing well._ "In the red zone"_ and then doing very well _"In the green zone"_. To make the movie by the deadline, keep yourself in the green zone. Or in other words, keep performance 100% or more.

The graph on the bottom is the map graph. It's basically the same as the big graph. But showing the whole period between the Start and the Deadline. 

To scroll the graph or position yourself on the map graph use the `MMB` Middle Mouse Button. Like scrolling with in Blender.

Let's look to the top bar in the Organizer. You have a bunch of buttons there. Let's look at what each button does.

`Project` opens the Project's folder in the default file browser.

`Story Editor` moves you to the Story Editor.

`Characters`, `Vehicles`, `Locations`, `Other` are showing you the list of Assets in each category. That's where you manage your assets.

`Analytics` returns you to analytics. Or refreshes this window if you are already in analytics.

`Main Checklist` opens you the main project's checklist.

`Update` let's you update the Blender-Organizer to the latest version without altering your project.

`Report BUG!` opens Issues on the git-hub.

`Analytics Help!` this one is a dynamic Help button. If you are in any place in the organizer. Let's say in Story Editor. This button will change to `Story Editor Help!`. This button opens a video tutorial about the current window you are in.

`Chat` opens our [Telegram Group.](https://t.me/blenderorganizer)

`Settings` are settings.


### How Blender-Organizer Calculates Percentages?

While we are on the topic of the Analytics. I gonna explain you a little bit about the current algorithm of percentage calculation. As a creator is good to know what are the terms that you are dealing with. 

So we established that Performance is calculated by comparing the percentage of the project to time passed. But how is percentage calculated.

The final percentage, the thicker line is an average between Assets/Scene calculation and the Main Checklist calculation. So both making the assets and checking off things in the checklist will effect our stats.

For the checklist it's calculating the percentage of the checked off tasks. 
Let's say we have 10 tasks and 4 of them are checked off. It's 40%.
In this case you have

         40%
         
         Task 1   - 100%
         Task 2   - 100%
         Task 3   - 100%
         Task 4   - 100%
         Task 5   -   0%
         Task 6   -   0%
         Task 7   -   0%
         Task 8   -   0%
         Task 9   -   0%
         Task 10  -   0%

Now if you add a sub-task into a task. The particular task becomes a kind a checklist of it's own. This allows making a very dynamic checklist. You can have 2 tasks. One having little amount of sub-tasks on non at all. And the other containing a complex tree of sub-tasks. And those 2 each hold 50% value for the whole checklist.

         45%
         
         Task 1   - 100%
         Task 2   - 100%
         Task 3   - 100%
         Task 4   - 100%
         Task 5   -  50%
             Sub-task 1 - 100%
             Sub-task 2 -   0%
         Task 6   -   0%
         Task 7   -   0%
         Task 8   -   0%
         Task 9   -   0%
         Task 10  -   0%



The more you will play around with the checklists. The more you will understand intuitively how it works.



To calculate the Assets Blender-Organizer uses a slightly different method. It looks at all folders of assets and checks first of all if an asset has a .blend file is `ast` folder. Means it's finished and ready to use. If it's there. This asset is automatically 100%. If not it's going to looks at the checklist for this asset.

For scenes it's a little bit more complex. In each shot... ( we gonna dive into it a little later ) you have 5 folders that the calculator cares about. `storyboard`, `opengl`, `test_rnd`, `rendered`, `extra`.

Each going to contain render files eventually. The calculator checks for `rendered` first. If a file is there. Any file. The shot is 100%. 
If no file is there it's going to check `test_rnd` and so on.

`rendered` - 100%
`test_rnd` -  80%
`opengl`   -  60%
`storyboard`- 40%
`extra`    -  20%

By finding the average for all the shots. In all the scenes. And then finding the average between the story and the assets. And then finding the average between this and Main Checklist. We find the true percentage of the whole project.

_Disclaimer! I'm not a math expert so if you know a better way to calculate things. Please contact us on our [Telegram Group.](https://t.me/blenderorganizer)_


### Story editor

Let's talk about the beast that is story editor.