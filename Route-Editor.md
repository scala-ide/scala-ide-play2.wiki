Route files are responsible of translating HTTP request into Action.

Below follows the set of features that are currently supported for the Route Editor.

# Syntax Highlighting

Syntax Highlighting for

* HTTP method
* URI static part
* URI dynamic part
* Action package part
* Action class part
* Action method name part
* Action method arguments part
* Comments

![Route Syntax Highlighting Preview](../wiki/route_syntax_highlighting.png)

Also it has preference page for syntax coloring.

![Route Preference Page for Syntax Coloring Preview](../wiki/route_preference.png)

# Auto Formatting

You can use ``CTRL+SHIFT+F`` (``COMMAND+SHIFT+F`` on Mac OSX) to format your route file.

![Route Formatter Preview](../wiki/route_formatter.png)

You can modify the spaces between columns in the corresponding preference page.

![Route Preference Page for Formatter Preview](../wiki/route_preference_formatter.png)

# Hyperlinking

(This currently only works for Java methods. Hyperlinking for methods defined in Scala sources is on the pipeline, you can track progress on this issue [here](https://github.com/scala-ide/scala-ide-play2/issues/3))

You can go to declaration of methods of the action part. It will be directed to the appropriate method, by getting the type of arguments.

![Route Hyperlinking Preview](../wiki/route_hyperlinking.png)