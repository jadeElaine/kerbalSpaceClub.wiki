This is the Kerbal Space Club Wiki.  Let's talk about process!

# Windows Install Process

1. Download TortoiseGit from https://tortoisegit.org/ and install
2. In steam, open kerbal's properties, and under the local files tab click browse local files

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-01.jpg) ![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-02.jpg)

3. Navigate to the parent folder, and renamed the "Kerbal Space Program" folder

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-11.jpg)

4. In the explorer right click context menu installed from tortoiseGit, select Git Clone.

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-12.jpg)

5. Check out the kerbalSpaceClub repository url (https://github.com/jadeElaine/kerbalSpaceClub.git), into a folder named "Kerbal Space Program"

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-13.jpg)

6. Select and copy all files in your renamed Kerbal Space Program folder.  (You can also cut, but i prefer to copy and delete afterward in case anything goes wrong in the process.)

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-15.jpg)

7. The copy process will likely complain that certain folders already exist.  saves, screenshots, etc.  Just merge and overwrite them for now.  As long as we don't both have the same save file names, we should be fine.

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-16.jpg)

8. Open up kerbal and play one of your maps, do cool shit, etc.

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-17.jpg)

9. When you're done, right click on your KSP folder and select git commit.

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-18.jpg)

10. Maybe give it some sort of name? I don't care so much about the commit log process on this really.  In this example I'm specifically committing my new save files from my Cockfosters map.  All the other crap is my mods.  In your first commit you will probably need to select everything in your save folder.  the persistent data / ships in the VAB/SPH folders, maybe some other stuff.  After you've committed them the first time it should automatically detect changes in the version controlled saves and this screen will mostly just be you typing a thing and hitting "commit."

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-19.jpg)

11. Committing will save your progress in git, but it won't automatically upload it to the github repository.  This can be useful if you are travelling / playing somewhere without solid internet access and you want to maintain a local backup.  In order to upload it to the cloud, select "push" in the screen that shows up after you commit.

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-20.jpg)

12. Next you have to specify where to commit it. (For now lets just keep everything master.  I may commit my mods at some point, and I can keep that on a branch if you like.) The first time you do this it will ask for your github credentials, after that it will automatically do.  

![](http://www.teera.net/kerbalspaceclubgraphics/Untitled-21.jpg)

Note: this step will not work until I list your user(s) as collaborators on the project.  That will also keep any rando's who decide to check out our stuff from fucking with our saves.  This way you only have to trust me.  *totally innocent grin* And I am trustworthy.  Trust me on that.
