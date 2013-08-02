A Play2 Template is a simple text file that contains small blocks of Scala code. Templates can generate any text-based format, such as HTML, XML or CSV.

Below follows the set of features that are currently supported for Template files.

* Scala Editing
  * [As-you-type Error Reporting](Template-Editor#Scala-Features#as-you-type-error-reporting)
  * [Auto Indentation](Template-Editor#Scala-Features#auto-indentation)
  * [Completion Proposals](Template-Editor#Scala-Features#completion-proposals)
  * [Hyperlinking](Template-Editor#Scala-Features#hyperlinking)
  * [Syntax Highlighting](Template-Editor#Scala-Features#syntax-highlighting)
  * [Text Hover](Template-Editor#Scala-Features#text-hover)
* HTML Editing
  * [Anchor-tag Hyperlinking](Template-Editor#HTML-Features#anchor-tag-hyperlinking)
  * [Code Folding](Template-Editor#HTML-Features#code-folding)
  * [Content Outlines and Quick Outlines](Template-Editor#HTML-Features#Content-Outlines-and-Quick-Outlines)
  * [Completion Proposals](Template-Editor#HTML-Features#completion-proposals)
  * [Javascript and CSS Syntax Highlighting](Template-Editor#HTML-Features#javascript-and-css-syntax-highlighting)
  * [Matching Tag Navigation and Highlighting](Template-Editor#HTML-Features#matching-tag-navigation-and-highlighting)
  * [Text Hovering](Template-Editor#HTML-Features#text-hovering)

# Scala Features
#### As-you-type Error Reporting

It shows compilation errors, in two levels.

* Compiling from template file into scala file.

![Template Error Template Preview](template_error_template.png)
* Compiling result scala file.

![Template Error Scala Preview](template_error_scala.png)


#### Auto Indentation

The template editor follows a very simple heuristic to automatically indent after a new-line character. By default, it indents to the previous line, except if there is an open parenthesis/brace on the current line, when it increases the indent by the tab size.

You can control the tab size and the tab-vs-spaces setting in the `Editors -> Text Editors` Eclipse configuration.

![Tab and spaces setup](tabs-vs-spaces.png)

#### Completion Proposals

By using ``CTRL+SPACE`` (``COMMAND+SPACE`` on Mac OSX) you can get the usual code completion popup inside Scala fragments.

![Template Code Completion Preview](template_completion.png)

#### Hyperlinking

You can hyperlink to elements of another Scala source file (Hyperlinking for elements of another template file or java file is not supported at the moment).

![Template Hyperlinking Preview](template_hyperlinking.png)

#### Syntax Highlighting

Syntax Highlighting for:

* HTML Tags: It provides different coloring for attributes, tag name, values, and string literals.
* Scala Code: It provides different coloring for different tokens of scala.
* Comments

![Template Syntax Highlighting Preview](template_syntax_highlighting.png)

Also it has preference for Play2 Template custom keywords:

![Template Preference Page for Syntax Coloring Preview](template_preference.png)

#### Text Hover

Whenever you go over a Scala identifier, it will show you its type.

![Template Text Hover Preview](template_hover.png)

# HTML Features

As of the Play2 0.4.0 plugin, the template editor sports a new array of HTML source-editting features.

#### Anchor-tag Hyperlinking

Hyperlink jump to files or websites of an anchor-tags' href path.

#### Code Folding

Expand or contract blocks of code.

  ![HTML Code Folding](template_html_code_folding.png)
  
#### Content Outlines and Quick Outlines

Quickly find, view, and jump between different regions of code. Activate the Quick Outline by press ``CTRL+O`` (``CMD+O`` on Mac OS X).

  ![HTML Content Outline](template_html_content_outline.png) ![HTML Quick Outline](template_html_quick_outline.png)

#### Completion Proposals

Just like in Scala code, press ``CTRL+SPACE`` (``COMMAND+SPACE`` on Mac OSX) to get code completion proposals of both HTML tags and attributes.

  ![HTML Completion Proposals](template_html_completion_proposals.png)
  
#### Javascript and CSS Syntax Highlighting

Within ```script``` and ```style``` tags, Javascript and CSS code will be syntax highlighted.

  ![Javascript and CSS highlighting](template_js_css_highlighting.png) 

#### Matching Tag Navigation and Highlighting

Quickly identify start and end tags, and jump between them.

  ![Matching Tag Highlighting](template_html_matching_tags.png)  
  
  ![Matching Tag Navigation](template_html_matching_tag_navigation.png)
  
#### Text Hovering

Hover your mouse over HTML elements to get a popup containing the elements description.