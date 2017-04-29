## Issues setting up development environment under ubuntu 16.04 


### Required packages:

#### Dev packages
`sudo apt-get install libqt5serialport5-dev` 

1. http://stackoverflow.com/questions/34918115/getting-no-qmlscene-installed-warning-in-qt-creator-on-ubuntu

`sudo apt-get install qtdeclarative5-dev`

#### Production packages
sudo apt-get install libqt5serialport5

### Issues with Qt:

If default Qt is not set to Qt5, change default by deleting symlink under /usr/lib/x86_64-linux-gnu/qt-default/qtchooser

`sudo rm /usr/lib/x86_64-linux-gnu/qt-default/qtchooser/default.conf`

create new default symlink

`cd /usr/lib/x86_64-linux-gnu/qt-default/qtchooser/
sudo ln -s ../../../../share/qtchooser/qt5-x86_64-linux-gnu.conf default.conf`
