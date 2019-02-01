# Supplementary information for Mac Users

This is an additional page to [Ionic and Cordova an Win 10](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2018/wiki/Ionic-and-Cordova-on-Win-10)

There are (quite a few) things which are different between the two operating systems, so although you can follow pretty much the same installations, some actions to be taken are different.

## 1. Useful Stuff
### Bringing up a 'terminal' (command line) from a folder in the Finder
You'll have to enable this facility:

1. Go to System Preferences
1. In the Preferences windoow, choose 'keyboard'
1. Choose 'Shortcuts'
1. In the left-hand pane, choose 'services'
1. In the right-hand list, make sure you switch on the setting 'New Terminal At Folder' in  'files and folders'.

Now, when you right click on a folder in Finder, you'll be able to bring up a command window there.

To test this, bring up the terminal in a folder, and type `pwd`. Check that the working directory of th terminal is the same as the folder which you spawned it from. 


### Showing Hidden Files
In macosx, any files prefixed by a '.' are hidden by the Finder. You need to change this setting.

1. Open Terminal 
1. use the following command:
```bash 
defaults write com.apple.finder AppleShowAllFiles YES.
```
1. Hold the 'Option/alt' key, then right click on the Finder icon in the dock and click Relaunch.

