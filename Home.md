Documentation of Play Support for Scala IDE.

# Getting the plug-in

Nightly builds are made available from the Scala IDE download site. The update sites are:

* for Play 2.0.x:
  * for Scala IDE 3.0.x on Scala 2.9 and Eclipse 3.7 (Indigo): http://download.scala-ide.org/play2/nightly_3.0-M_indigo_2.9-M/site/
* for Play 2.1.x:
  * for Scala IDE 2.1.x on Scala 2.10 and Eclipse 3.7 (Indigo): http://download.scala-ide.org/play2/nightly_3.0-M_indigo_2.10-M/site/
  * for Scala IDE 2.1.x on Scala 2.10 and Eclipse 4.2 (Juno): http://download.scala-ide.org/play2/nightly_3.0-M_juno_2.10-M/site/

# Route Editor

## Features
### Syntax Highlighting

Different Colors for

* HTTP method
* URI static part
* URI dynamic part
* Action package part
* Action class part
* Action method name part
* Action method arguments part
* Comments

![Route Syntax Highlighting Preview](wiki/route_syntax_highlighting.png)

Also it has preference page for syntax coloring.

![Route Preference Page for Syntax Coloring Preview](wiki/route_preference.png)

### Formatter

You can use ctrl+shift+f (command+shift+f) to format your route file.

![Route Formatter Preview](wiki/route_formatter.png)

You can modify the spaces between columns in the corresponding preference page.

![Route Preference Page for Formatter Preview](wiki/route_preference_formatter.png)

### Hyperlinking
You can go to declaration of methods of the action part. It will be directed to the appropriate method, by getting the type of arguments.

![Route Hyperlinking Preview](wiki/route_hyperlinking.png)

# Template Editor

## Features

### Syntax Highlighting

It provides different colors for these partitions of code:

* HTML Tags: It provides different coloring for attributes, tag name, values, and string literals.
* Scala Code: It provides different coloring for different tokens of scala.
* Comment

![Template Syntax Highlighting Preview](wiki/template_syntax_highlighting.png)

Also it has preference page for syntax coloring.

![Template Preference Page for Syntax Coloring Preview](wiki/template_preference.png)

### Error Representation

It shows compilation errors, in two levels.

* Compiling from template file into scala file.

![Template Error Template Preview](wiki/template_error_template.png)
* Compiling result scala file.

![Template Error Scala Preview](wiki/template_error_scala.png)

### Text Hover

Whenever you go over each scala element, it will show you the type of that.

![Template Text Hover Preview](wiki/template_hover.png)

### Hyperlinking

You can hyperlink to elements of another scala file. Hyperlinking for elements of another template file or java file is not supported for the moment.

![Template Hyperlinking Preview](wiki/template_hyperlinking.png)

### Code Completion

By using ctrl+space (command+space!) you can use code completion inside scala part of your code. You **cannot** use it rightly after '.' or '@'. So you have to enter at least one character of the desired method or class, in order to get the suggested ones.

![Template Code Completion Preview](wiki/template_completion.png)