## Motivation

In the past we have used text based tools and there's a surprising amount you
can do with regular expressions. However once context becomes important they
can become a liability. In those cases it is much better to have the parse
tree.

At the moment the tool is only able to flag up where a style rule has been
broken. For some things this is the best we can hope for but for others
we might aspire to correct the problem.

For instance the current check for missing `implicit none` statements might,
in the future, insert them where they are missing.

## Design

Some UML class diagrams have been prepared which may be found in the
`documentation` directory. These make use of the
[PlantUML](https://plantuml.com) tool to render.

## Usage as a library

At the moment `stylist` is a command-line tool but it might be useful for it to be used as as a library by, for instance, IDEs. 

## Ideas

Potential ideas. They may not all be good ideas.

Data driver (file based) style definition rather than code based.

Data driver (file based) extension mapping.

List possible languages and preprocessors from the command line to help build up extension map arguments. Also list existing extension maps.

PEP8 tool which makes use of pycodestyle, thus allowing Python to be handled as well. What to do about files which don't have an extension?
