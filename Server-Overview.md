[More on the concept of the ideas' box](http://www.ideas-box.org/index.php/en/)

# Generic

* everything must be ROBUST and DEAD SIMPLE, just like a 2CV car
* everything must be well documented, to make the community and the box managers as autonomous as possible

# System

* Debian Jessie is the preferred base
* it should be easy to install / reinstall a server from scratch
* it should be easy to upgrade a server from any point in the history to the last version available
* allow to reinstall from an hard drive / USB key
* allow to easily backup from GUI
* allow to backup just plug in an USB key with a ".backupme" file
* allow to backup even if nothing starts (but the system itself)
* allow to easily get logs plug in an USB key with a ".logme" file
* allow to take remote control when Internet is ON

## Deployment and upgrades
* use a custom Debian distrib?
* use a custom package repository?
* use Docker?

# Applications

## Ideasbox.lan (Django app)
* must be at top of UI good practices, very very simple and intuitive
* must be multilingual (available languages configurable per box)
* members management:
  * user creation
  * must be possible to define custom field *per* box (like refugee number)
  * rights management: members, editors, staff 
* blog publishing
  * very lite and intuitive admin (search/edit, soft delete, editable: title, subtitle, text, date, author)
  * very simple text management (bold, italic, title 1/2/3, link)
  * picture management
  * video management
* library management
  * book notices creation
  * book specimens creation
  * ISBN services call to populate notices
  * book loan / back
  * notices / books export / import (including PMB format support, mainly for migration)
  * books catalogue browsing / searching
* box content showroom
  * tablet apps description
  * box services description
* entrance API (endpoint for RPIs)
* box server management:
  * full or per application backup / restore (db, files…)
  * service monitoring / start / restart / etc.
  * log export
  * network management
  * config management
* box analytics
  * entrances (by genre, age, time, module), must be anonymous data
  * books loan
  * should be syncable with some central server at some point

## Third party services
### Wikipedia offline (using kiwix)
* languages installed must be configurable per box
* should be easy to upgrade when Internet OR from USB key / external hard drive

### Khan Academy offline (using KA-Lite)
* languages installed must be configurable per box
* should be easy to upgrade when Internet OR from USB key / external hard drive

### local OpenStreetMap map of the box area
* the map installed is configured per box
* should be lite and auto-updating when Internet OR updated by hand from USB key / external hard drive

# Ideas Box network sync

Need: content make on a box should be, when possible, available on other boxes and
on a central server (like made.in.ideasbox.org).

* it should be possible to make the sync by hand, with an USB key, when no Internet

# User stories
* The Kavumu box webpage has suddenly become unavailable; Ulrich, the box manager, need help to investigate and fix the issue; we need him to give us as much logs as possible, but he doesn't know how to ssh on a server and run command lines
* The Khan Academy has new French videos, we want all the French speaking box to get them; Maurice will take a USB key with new videos from Bujumbura, and go in every camps to upgrade the videos
* The ideas box application has been upgraded, we need every box to be up to date
* A new service is available for the boxes, we want to take the opportunity of Maurice going on every Burundi's box to make this service available everywhere
* A box seems to be totally messed up, Maurice is going there to see what happen; it takes with him a hard drive with an up to date image; he doesn't know how to ssh or run a command line, but we need him to be autonomous to backup totally the data from the box, reinstall, and then restore, including network configuration

# Notes
* use only SQLite to make it easy to backup / restore?
* use custom apt repository for managing upgrades?
* put every user content in /var/data (including SQLite) to make it easy to backup / restore ?
* is it possible to have a package repository pointing a certain USB key? and then running the update/upgrade only when this keep is plugged in?
* do we keep the agenda module?
* can we use our auth for Khan Academy? What about password management? Not sure we should go this way
* the server has no screen => make that the TV can be used as server screen for debug (now the TV doesn't have VGA connector, not sure hdmi is the best connector to debug)