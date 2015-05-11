The Play2 plug-in provides first-class support for Play2 Route and Template files in Eclipse, _for both Java and Scala projects_. In practice, what this means is that some of the features your are used to having in the Scala or Java Editor (e.g., syntax highlighting, errors-as-you-type reporting, code completion, hyperlinking) are also available when editing Play2 files.

# Requirements

* [Scala IDE 4.x](http://scala-ide.org/download/sdk.html)
* [Play 2.x](https://playframework.com/)

# Supported Play versions

This plugin provides Eclipse supports for Play 2.3.x projects. However, this plug-in should work also with older versions.

# Dependencies

* **Eclipse WTP**: The Play2 plug-in depends on the [Eclipse Web Tools Platform (WTP) Project](http://www.eclipse.org/webtools/). There are two ways in which the Eclipse WTP Project can be installed:
  * **Automatically**: when installing the Play2 plug-in through one of the update-sites detailed below, check the box `Contact all update sites during install to find required software` as seen in the screenshot below.
  
      ![Automatic WTP Installation](https://raw.github.com/wiki/scala-ide/scala-ide-play2/wtp_install_option1.png)
    
  * **Manually**: Eclipse WTP can be manually installed using an update-site specific to your version of Eclipse.
      + For Eclipse 4.4 (Luna), use:  http://download.eclipse.org/webtools/repository/luna.


# Installing the Play2 plug-in (stable)

* Install the Scala IDE. _Even if you plan on using Play2 from Java, installing the Scala IDE is a requirement_.

* The latest stable release of the Play2 plug-in can be installed via **the same** update-site that you used to install the Scala IDE (yes, the one that you used just above). The Play2 plug-in is listed under the Scala IDE plugins group.

    ![Automatic WTP Installation](https://raw.github.com/wiki/scala-ide/scala-ide-play2/wtp_install_option1.png)

# Installing the Play2 plug-in nightly

Alternatively, if you like to stay on the cutting edge, you can install the nightly build of the Play2 plug-in using the following update-site: http://download.scala-ide.org/play2/2.11.x/nightly-scala-ide-nightly-e44/site/

# Tutorial

If you are new to Play2, read the [Play Eclipse setup guide](https://www.playframework.com/documentation/2.3.x/IDE#Eclipse).

# Supported Features

Check out the [[Features]] page.

# Report Issues

Please, make sure to file tickets for any issue you may experience in [the project's issue tracker](https://github.com/scala-ide/scala-ide-play2/issues).

# Get Involved

The Play2 plug-in could certainly use your help. Get involved now! Just [pick a ticket](https://github.com/scala-ide/scala-ide-play2/issues) you would like to work on, and drop us a note in the [scala-ide-dev Mailing List](https://groups.google.com/forum/#!topic/scala-ide-dev/). We'll be glad to have you in the Team!