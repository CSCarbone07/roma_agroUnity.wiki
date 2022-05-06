Welcome to the AgroUnity wiki!

# Unity installation with Unity Hub

AgroUnity is a Unity project. Thus you need to install Unity to use this project.

## Installing Unity Hub

The Unity Hub app is the easiest way to install Unity in any system.

### Install with app image (Recommended)

You can download the .AppImage **(a portable image)** at:

https://unity3d.com/get-unity/download

To open Unity Hub just open the downloaded image. If you are on a Linux system and the image won't open right away, make sure to run the `chmod` command in the image directory:

```
sudo chmod +x UnityHub.AppImage
```

### Install with terminal

Using the .AppImage mentioned above is the recommended method even in Linux. But if you prefer to install Unity Hub using terminal commands, follow the instructions at:

https://docs.unity3d.com/hub/manual/InstallHub.html#install-hub-linux

## Activate and install Unity

Once you open Unity Hub, installing Unity is very straightforward. The steps needed are:
1. Make sure you are in the preferences tab (clicking the gear icon on the upper right)
2. Log in (create a Unity account if you don't have one)
3. Add a license in the license management (there is a free version if don't use Unity professionally or if your organization has not made more than 100 000 USD in the previous fiscal year).
4. Exit preferences by clicking the upper left arrow.
5. Go to the installs tab on the left and click on "_add_" in the upper right corner
6. Make sure to install the Unity 2020.x.xxxx (LTS) version

# Get the AgroUnity project

Clone our project in your directory of preference

For Linux systems I prefer to have it on `~/Documents/UnityProjects`

```
mkdir ~/Documents/UnityProjects
```
```
cd ~/Documents/UnityProjects
```
Clone the project
```
git clone git@github.com:CSCarbone07/roma_agroUnity.git
```

Now add the project to Unity Hub in the "_Projects_" tab on the left and clicking on the "_add_" button on the upper right. 

Sometimes on fresh installs adding project won't work (nothing happens after adding). For me this is commonly solved by creating a random project on the folder with the "_new_" button, you use the default options during creation. After that just reopen Unity Hub and it should be possible.
