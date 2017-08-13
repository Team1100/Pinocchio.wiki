# One Giant Step for You, One Giant Leap for Our Robot!

## Configuring eclipse
![](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/289/056/original/2f88f426-931f-46ae-b37a-554a959b09be.png?1483509874)

There are a huge number of configuration options for eclipse to set up the environment for your preferences. One good one is "Save automatically before build." Basically, this is just allowing your code to be automatically saved each time you run your code.

To set this, go to Window -> Preferences -> General -> Workspace -> Check Save automatically before build -> OK

## Automatic Updates
![](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/289/029/original/161f846b-d315-4c8b-b36d-e51dbe81a7d5.png?1483509845)

With Automatic Updates enabled, Eclipse will check for updated versions of WPIlibs each time it starts and inform you if an update is available. This will help insure you are notified of new versions of WPILib.

To enable Automatic Updates, select Install/Update then Automatic Updates. Check the box at the top to Automatically find new updates and notify me. Select the radio button to Look for updates each time Eclipse is started. Then click OK.

## Installing the development plugins
![](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/289/021/original/7255971c-a1a7-4f32-91d9-7b868f5604c8.png?1483509837)

Select "Help"

Click "Install new software".

From here you need to add a software update site, the location where the plugins will be downloaded. Push the "Add..." button then fill in the "Add Repository" dialog with:

Name: FRC Plugins

Location: http://first.wpi.edu/FRC/roborio/release/eclipse/

Click "OK".

## Selecting the correct plugins

![](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/289/033/original/98cc09fa-fca6-4426-84c1-e82655863389.png?1483509850)

Click the arrows if necessary to expand the WPILib Robot Development menu.

Select the WPILib Robot Development plugin for your desired language (you can install both if you wish to try programming in both languages)

Click Next, Next on the next page, then click the radio button to accept the license agreement and click Finish
If you receive a Security Warning prompt, click OK to continue.

When prompted, restart Eclipse. After Eclipse restarts and you select your Workspace (if prompted) you will see a dialog that says Installing Java. This details the installation progress of the plugins, wait for the install to complete before proceeding. This dialog should only appear when the plugins are first installed or updated.