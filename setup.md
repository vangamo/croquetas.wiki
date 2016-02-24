# System requirements:

1. Install nodejs, npm
1. Install lib32z1 lib32ncurses5 lib32bz2-1.0 libstdc++6:i386 (for running 32bit process)
1. Install g++ (G++ compiler)
1. Install JDK8  (setup JAVA_HOME)
1. Install Android SDK Platform, Android SDK Tools, Android SDK Platform Tools, Android Build Tools, Android Support Repository, Android Support Library, Google Play Services and some system images. (setup ANDROID_HOME)
1. For iOS developments: [Setup OS X](http://docs.nativescript.org/start/ns-setup-os-x)


# Installing nativescript:
`sudo npm install nativescript -g --unsafe-perm`
`tns doctor # (to check it)`

# Creating the project:
`tns create ILovePlatos --appid com.vangamo.ilovedishes --template typescript ; ln -s ILovePlatos croquetas`

# Adding dependencies:
Add to package.json inside dependencies, the following two modules:
`    "nativescript-floatingactionbutton": "^0.2.3",`
    `"nativescript-google-maps-sdk": "^1.2.2",`
Then, run npm install  (It will appear warns about no description, no repository field, no readme data and no license. It's normal because tns create doesn't fill it).

# Adding platforms:
`tns platform add ios`
`tns platform add android`

