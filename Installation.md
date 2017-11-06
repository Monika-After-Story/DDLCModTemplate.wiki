Installation for the DDLC Mod Template is fairly painless, but you will need to download a few things.

First, go to Renpy.org and look for the [latest releases](https://renpy.org/latest.html). Download the SDK for your platform, and follow the installation instructions. Open Renpy, and select a folder for it to store projects in. Remember the name of this folder, since you're going to be using it soon.

Next, you're going to want to download the template. There are several ways to do this. To get the latest stable release, you can go to the [releases page](https://github.com/therationalpi/DDLCModTemplate/releases) and select the newest version listed. This is recommended for most users. If you would like to use one of the experimental builds, you have a few options. First, you can go to the [top level of the repository](https://github.com/therationalpi/DDLCModTemplate) and click the green button labeled "Clone or Download." Choose the option Download Zip, which will give you a new file that you can use.

While it's possible to fork this repository directly, it's not recommended if you are planning to make your own mod, since you'll be making extensive changes to your code. Feel free to start a fresh git repository with our files as a base.

Place the folder with your template files in the working directory selected for Renpy. The project should now show up in the project list in the Renpy launcher, but it can't run just yet.

You still need some assets from DDLC that aren't distributed in this package. Download DDLC (or open the folder for your copy that's already installed) and navigate to the `game` directory. Inside you'll find four archive files: `scripts.rpa`, `fonts.rpa`, `images.rpa`, `audio.rpa`. Copy those files to the `game` folder in the template.

Now, Renpy should be able to launch the template. Go through the tutorial to learn more about using Renpy.