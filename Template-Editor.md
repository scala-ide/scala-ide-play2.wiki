A Play2 Template is a simple text file that contains small blocks of Scala code. Templates can generate any text-based format, such as HTML, XML or CSV.

Below follows the set of features that are currently supported for Template files.

* [As-you-type Error Reporting](Template-Editor#as-you-type-error-reporting)
* [Auto Indentation](Template-Editor#auto-indentation)
* [Completion Proposals](Template-Editor#completion-proposals)
* [Hyperlinking](Template-Editor#hyperlinking)
* [Syntax Highlighting](Template-Editor#syntax-highlighting)
* [Text Hover](Template-Editor#text-hover)

# As-you-type Error Reporting

It shows compilation errors, in two levels.

* Compiling from template file into scala file.

![Template Error Template Preview](../wiki/template_error_template.png)
* Compiling result scala file.

![Template Error Scala Preview](../wiki/template_error_scala.png)


# Auto Indentation

The template editor follows a very simple heuristic to automatically indent after a new-line character. By default, it indents to the previous line, except if there is an open parenthesis/brace on the current line, when it increases the indent by the tab size.

You can control the tab size and the tab-vs-spaces setting in the `Editors -> Text Editors` Eclipse configuration.

![Tab and spaces setup](../wiki/tabs-vs-spaces.png)

# Completion Proposals

By using ``CTRL+SPACE`` (``COMMAND+SPACE`` on Mac OSX) you can get the usual code completion popup inside Scala fragments.

![Template Code Completion Preview](../wiki/template_completion.png)

# Hyperlinking

You can hyperlink to elements of another Scala source file (Hyperlinking for elements of another template file or java file is not supported at the moment).

![Template Hyperlinking Preview](../wiki/template_hyperlinking.png)

# Syntax Highlighting

Syntax Highlighting for:

* HTML Tags: It provides different coloring for attributes, tag name, values, and string literals.
* Scala Code: It provides different coloring for different tokens of scala.
* Comments

![Template Syntax Highlighting Preview](../wiki/template_syntax_highlighting.png)

Also it has preference for Play2 Template custom keywords:

![Template Preference Page for Syntax Coloring Preview](../wiki/template_preference.png)

# Text Hover

Whenever you go over a Scala identifier, it will show you its type.

![Template Text Hover Preview](../wiki/template_hover.png)
