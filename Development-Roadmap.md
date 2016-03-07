This is a a rough roadmap for Ideascube. There might be a bias since this road map is intended to fulfil BSF needs. BSF supports this project. for the collaborative roadmap, have a look at[project's issues](https://github.com/ideascube/ideascube/issues).


# Media center

Release version / date : April

* Adapt media center view for e-readers media-center
* Add typed media center page
* More tags available on the media center home page
* Pull specific content from the media center on the home page
* Add "browse by language" card in media center
* Allow to change number of items per page in media-center
* Allow to switch from preview to list in media center
* Loop on a video
* Integration with the catalog server

https://github.com/ideascube/ideascube/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.9+label%3Amedia-center


# Packaging

Configuration file problem : 
* create 1 main package for the software
* 1 dependencies package for the configuration files

# Package manager

Release version / date : asap

Content must be easily downloaded and updated. The package manager allow ideascube to access to a catalog  server and browse available content. 

# UI

Release version / date : june 

* Create a UI for the package manager.
* Improve the current UI

Designers needed.

# Analytics

 en cours

# OPDS support (read only)

Release version / date : May

Release version : -

The content catalog of Ideascube uses the yaml format. However, there other catalog format. There are [dozens of OPDS content catalogs](http://wiki.mobileread.com/wiki/OPDS#Online_OPDS_Catalogs). Ideascube must be able to read an [opds](https://en.wikipedia.org/wiki/OPDS) catalog.  implementing this in ideascube would allow us to extend drastically the content accessible through ideascube.

A smart move would be to help the kiwix project to implement the opds standard for the content available as zim format. This will benefit both to ideascube and kiwix projects.

# Metalink

Release version / date : May

**Ideascube content catalog** must implement [Metalink](http://www.metalinker.org/). Metalink is an extensible metadata file format that describes one or more computer files available for download (http, ftp, peer2peer). It specifies files appropriate for the user's language and operating system; facilitates file verification and recovery from data corruption; and lists alternate download sources (mirror URIs). 

* Using metalink will allow a user to continue his or her download even if a content server fails or is disconnected. 
* Since it's a decentralized approach of storage content, the download cost will stay low even if the volume skyrockets
* anyone will be able to host content and create mirrors of content

# Zim Index

Release version / date : ?

Since ideascube use extensively zim files, we need to improve this format to fit our needs. One of the main problem with the zim files is that the indexes are not integrated in the file itself. We need to improve the format and integrate the index within the file. We need this to smooth up the content download and update process.

# Zim creator

Release version : asap

This is not in ideascube however this is something we need. Since ideascube can read and download zim file, to improve our content catalog we must allow LWB staff and anyone actually to be able to create zim files from any website and in the future. @almet has published https://github.com/almet/zimit. We need a user interface to allow anyone to use it.