## Introduction

**Pipes' Graph Language**, **pgl**, is a **Domain Specific Language**, simple and generic, to describe component-based software architecture through the declaration of pipes, _components_, and their connections, through _connectors_.  Pgl gives the user a Java package (with classes written in dynamic Java code) ready to be added to any Java project within only a few steps. It also generates the architecture correspondent **dot file**.

![Dot](https://github.com/specs-feup/PipesGraphLanguage/blob/master/dotfile.dot.png)

Since it is a generic language, the domain is solely based on the code that the user is free to define for each pipe. A system needs to be component-based to be written in this language. [A component is a reusable program building block that can be combined with other components.](http://whatis.techtarget.com/definition/component)

Pgl was developed in Eclipse, using [Xtext](https://eclipse.org/Xtext/). You must install Xtext and you should read its tutorials before you try to understand this project.

