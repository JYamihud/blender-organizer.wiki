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

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleDownloadZip.jpg)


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

If you have python2 installed and you are in the right folder do:

`python2 blender-organizer.py` _Note: that if you renamed blender-organizer.py to something else. Type that name you've called it instead._
### Trouble-Shooter
If you run the organizer and you see the Trouble-Shooter in the terminal. Probably you are missing some key python-modules on your system. It will explain you step by step how to install what's missing. 

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleTroubleShooter.jpg)
                                                                 

_Note: This feature could become outdated very quickly. If something doesn't work or problem proceeds even after installing the packages. We need to know. So contact us ether in Issues on git-hub or even better in the [Telegram Group.](https://t.me/blenderorganizer)_

### Snapping Organizer To Menu

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleSnappingOnUnityDesktop.jpg)

Okay the organizer is running and everything is good. But you don't like that you need to open a terminal every time you want to use it. On Ubuntu 16.04 (One I use currently) on the Unity Desktop environment you could just select Lock To Launcher by clicking on the app icon with the right mouse button. And it would do the job for you.

I've checked the new Gnome installation. (August 2020) and it worked as well.

Unfortunately most some desktop environments do not have something like this in their features. 

So I gonna quickly make a tutorial of how to configure a software to the software menu, or the favorites tab. And it's not only for organizer. You can do anything like this. Any file basically can be run as a software. You could put your favorite movie into your favorite tab on Gnome using it. And it will just work.

**Step 1. We need to find where .desktop files are stored.**

On my system the configuration files (.desktop) are stored at

`/home/username/.local/share/applications/`  _Note: /home/username is your Home directory and username is your username. Also folders with . in the beginning like .local , .config, .somethingelse are concidered hidden. You need to go to View > Show Hidden Files or something similar to see them._

Also keep in mind that on your Distribution or your particular Desktop Environment the location of this folder can be something else. But if you explore for a bit you will find it. It's hard to mistaken it for something else.

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleDotDesktop.jpg)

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

Now you maybe already understood that we going to copy the whole file. And change a couple of things. 

What we care about are `Name=`, `Icon=`, `Path=`, `Exec=` and we want to delete the `OnlyShowIn=Unity;` because if you are using Unity you probably will not need to do this to begin with.

At `Name=` put the name of your desire, project. Name of the favorite movie.

At `Icon=` put a path to a .png image that will be the icon in the search menu. 

At `Path=` put the folder where the file is. Your project folder. The folder where you store your favorite movie.

At `Exec=` put the command you type in terminal to start your file. `python2 blender-organizer.py` , `vlc ImNotEvenHuman.mp4`

And then save it into the folder you found with a .desktop in the end. And search for it in your application menu.

On some desktop environments you will have to right click on the .desktop file and under `Permission` check the box that says` Allow executing file as program`. 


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

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleAnalytics.jpg)

So let's look a the Analytics window first. Because it's the one you start the Blender-Organizer with. If you have a fresh install you probably have in the Schedules box a few already scheduled things. They are highlighted in Blue because they are not actually for today. But for the current day what ever it might be. 

_A hack to make it work is to schedule something to 30/07/1997. My birthday._

There are there as a little tutorial /  reminder so you would not forget to setup the organizer in the Analytics window. First of all you need to make the Blender-Organizer know what is the deadline. So you would know if you are making the project in time or not.

You can see on the image above in Bright Green "Deadline Settings". It's the start and end dates for the project. The performance value in the center is comparing percentage of the time passed to the percentage of the project done. If you below 100% performance it means you are not doing well. And you need to speed up or extend the Deadline.

Now the green and red line graph is the Pulse graph that compares percentages between a given day and a previous day. The pulse graph is there to help you stay motivated. If it becomes flat it will be colored red. Means little to no actual progress is happening in the time frame. 
Every bit spike in the graph will be marked with a star. Making you understand where you've done a good job. I've made so the titles that say how good a given part is are chosen at random. So you would not feel bored looking at the analytics. You can refresh the analytics multiple times and see how the words actually change.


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

So if you have a checklist with 10 tasks and 4 of them are checked. And one of them has 2 sub-tasks. From which 1 of them is checked. The one task will be 50%. Resulting in the whole checklist being 45%. You can put up to 999 levels of sub-tasks. (it's a python recursion limit)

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

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleStoryEditor.jpg)

You can imagine Story Editor as some kind a Node system. And it's something like a node system. But not quite. In the Story Editor you are not creating a little program like let's say in the Node Editor in Blender. Story Editor is a visual approach to writing scripts.

There is an approach  that tells people to write each scene on a card and then you can put those cards on a wall in an order that will make sense to you. You can use thread to connect things together and making a complex and deep story.

For the sake of simplicity. Instead of calling them Nodes. Story Editor refers to those peaces of data as Events. Events in a story world. Not the computer world. To get down to it you have 4 layers of the Event thing.

      EVENT|
           |SCENE|
           |     |SHOT|
           |     |    | ITEM

In the your scrip you can have as many Event as you like. In each event as Many scenes as you like. In any scene as Many shots as you like. In any shot as many items ( assets ) as you like.

I'm going to refer to assets as items from now on. Because it's how they are represented in the Story Editor.

So basically Event is a block of text. A node so to speak that you can move anywhere in the space of the Story Editor. You can conceptualize the space in some useful to you way. I like to imagine the X axis as the time in the wold of the film. And Y as some kind a location separation. 

You have the arrows, or the connection between the nodes. That will act as the edit of the film. So if you want to make something as complex as Memento where it's a ballet of inter-cutting between forward moving parts and backward moving parts. And the movie ends in the middle of the story. You can do it in story editor very simply.

Because it's easy to connect and disconnect scenes from each other. You can store multiple versions of each scene at ones in the same file. Basically having access to everything you need to write a story.

Let's talk about the tool bar with icons on the top left. I gonna go from the left to the right what each of them does.

`Event` adds event to the story editor space. Automatically creates a scene. `N`

`Arrow` connects events to one another to create a narrative from individual scenes. It connects scenes together. Not events. If event is empty of scenes it wont connect to nothing. `A`

`Split` if you have more then one scene in one even. This will chop the event into 2 parts of your choice at the edges of the scenes. `K`

`Marker` similar to markers in Time-line in Blender. Makes a vertical line. `M`

`Item` Makes a link to an item right in the space of the story editor. `L`

`Image` Makes a link to an image right in the space of the story editor. `I`

Inside the event to make a scene there is a simple code structure. It's something like HTML. `<scene>"Name of the scene" Text of the scene </scene>`
You will be presented with this kind a thing right away when making a new event. If you want to add another scene to the event open a new `<scene>` after closing the previous one. 

For shots, items, images and dialogues you have a little tool bar in the event editor. `Mark Shot`, `Mark Item`, `Dialogue`, `Insert Image`.
Those will do the coding for you. Shot and Item are not too far away from the scene. `<scene>"Name of the scene" <shot>"Name of the shot" <item>"/dev/chr/Johnny"Johnny</item> is walking down the street.</shot> </scene>`

Note the names of the shot and the scene are happening with in the " ". Those 2 names will be referenced to make the folders in the `rnd` folder.

`<scene>"Scene_1"<shot>"Shot_1" Text of the shot</shot></scene>` will make a folder `/rnd/Scene_1/Shot-1`

Now this is not happening automatically so you could be free to write as many drafts and treatments as you'd like. But in the menu on the right if you have a shot without a folder it will have a button `Generate Shot's Folders` after click which the folder will be generated.

Note also that Story Editor doesn't track if you have a given name of a scene of a shot present in any other place. So If you set the same names it will result in the same folder combination you will just have a link to the same folder from 2 different scenes. So if it happened now you know why.

To make the analytics algorithm to count the scene as a part of the movie. ( Because you might have a large amount of drafts or cut scenes still present in the story editor space ) you need to connect the first scene to the Starting event. And the last Scene to the End Event. This way the blender-organizer will know that those scenes are actually the parts it needs to calculate.

If you want to see only the scenes percentage. Not the whole project. There is a progress bar on top of the Story Editor window. 

We already discussed the folders in each shot `storyboard`, `opengl`, `test_rnd`, `rendered`, `extra`. So let's talk about the blend files and what you can do with them.

To add a blend file to the shot there is a button called `Add New Blend File` which will copy `/py_data/new_file/empty.blend` into the shot's folder with a name you will choose.

Every blender file apart from an ability to open them by clicking on the thumbnail has 3 little buttons on the side.

`Render` that's designed to render animation. About that later.

`Copy` that will basically copy the blend file to paste it into another shot. ( above the `Add New Blend File` will appear the paste button )

`Link` to link finished assets into the blend file.

You can have as many .blend files in the shot as your computer can handle.

Let's talk about the render button.

So the first movie that was done on Blender-Organizer "I'm Not Even Human" started on 2 very cheap, slow laptops. There was no graphics card. There was a lot of over heating. And everything was just too terrible. Few couple of shots of the movie ( the first scene ) was rendered a standard way. Using a built in Blender normal Render Animation. And even tho I was smart and used images for the output. Computer couldn't handle it and Blender was crashing in the middle. Sometimes one or two frames would render out and crash.

It meant a couple of things.
* I couldn't put it overnight.
* I need to constantly maintain it.
* It was a nightmare.

So I started experimenting. Lowering poly-counts. Lowering resolution, samples. Maybe I even got a couple of frames more then usually. But the problem persisted. 

In blender there is a mode to run blender without the UI. It you use blender from terminal you can do `blender -b` and it's going to start without UI. You can look at `blender --help` to see a complete list of commands that you can use when you start it on the background. Including rendering.

Running a normal render animation like that has the same issues. To instead I've written a script that checks if a frame appeared in the folder and if not. Do it again. Even tho some frames were rendering twice. I could not put it over night. And it was a inception of the current render function in the Blender-Organizer.

When you click it. You have a basic UI. Start frame , end frame. File format, folder destination. And when you click render. It runs this bullet proof algorithm that will persist at making sure you have all the frames and nothing is crashed.

![](https://raw.githubusercontent.com/JYamihud/updates-manager/master/WikiPics/Blender-Organizer/ExampleRenderer.jpg)

Let's talk about every function in a little detail.

`Tutorial` will open a video explaining how to use the renderer.

`Start` `End` Are the start and end frames of your animation. Click the little blender icon to retrieve the numbers from the blendfile.

`Format` choose a file format of the render. Options `jpg`, `png`, `exr`, `hdr`.

`Folder`, choose a folder to where to render. Options `storyboard`, `opengl`, `test_rnd`, `rendered` or Custom folder.

`CPU/GPU Split` Will split the render between CPU and GPU based on the fraction below. If your GPU is roughly the same speed and CPU it's fine to keep the fraction at 50%. But if GPU is way faster. Slight the slider a little toward GPU. This setting will create 2 additional blend-files which are copies of the one you clicked to render. One will be setup to CPU and the other one to GPU. And they will render at the same time. Note this function doesn't work yet with Render Lists.

`Delete Frames Before Rendering` we've talked about the nature of the algorithm to always check for missing frames. So if you made a change in the file and want to re-render it. The algorithm will find no missing files. Since they are already exist. And will call the render finished before even starting. If you want to instead do render from scratch. If you check this box and hit render it will first of all wipe the folder clean of any file. So be careful when using on Custom Folder. Or anywhere really. 

`Use Render Lists` so this is an interesting feature.  Let's say you have a sequence of short shots. And you want them all to be done overnight. You could put one rendering and then another. But then it's the same problem as in the beginning with crashing. You will need to constantly manage it. So render lists are like playlists in media players. You can add a bunch of files into a render list. And then execute the whole render list.
To make it use the `Just Save`  instead of `Render` because you don't want to start the render until you've added all of the files. And on the top panel on the right side you have a bigger render icon. It's render lists. There is a big render button to launch all of the files one after the other.

Beside that button there is a button that opens the sequence editor file and a script previewer. That let's you read the script in the order of the connections. Or export it into a LibreOffice document for printing and other things.


### Items tabs. (Characters, Vehicles, Locations, Objects)

They are relatively straight forward. A folder type menu with a list of your item of a specific category. And add button to add new items. 

When you enter an Item. You have a preview, list of blender files and previews of all 3 folders (Renders, References and Textures) right in the frame. 

Beside the preview there are some buttons I want you to pay attention to.

`Folder` will open the folder of the current item.

`Checklist` will open the checklist of the current item.

`And New Blend File` will add new blender file.

`Configure Item` will generate the `ast` blend file and configure the file for linking.

`Refresh` will show refresh the folders in case new files appear.

`Edit Preview` will change the item's thumbnail. So you could see what's inside in the list.
