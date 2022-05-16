An overview of the important classes is depicted in the UML diagram below. An introduction to UML class diagrams can be found e.g. [here](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/).

- Outlined are the classes that have you have direct contact with and the classes they are inheriting from.
- In the top part of the class are the attributes ("member variables") the lower part shows the methods of the class ("member functions").
- The arrows can be read "is a child of" or "extends" and outline the inheritance of classes.
- Methods shown in *italic* are *pure virtual*.
- Missing are the special member functions and most of the private members and methods (`…`). An exception is the pure virtual *`Think(…)`* function that has to be implemented in your `Player`, `Headquarter` and `Base` classes and is executed by the game framework in every iteration.
- Please change all occurrences of `TEAMNAME` (foldername and in codefiles) to your chosen teamname. 
- Please only edit/add files in the folder `/src/TEAMNAME` respective the namespace `oop::TEAMNAME`. 

<img src="https://user-images.githubusercontent.com/20948931/168556739-4d771fa3-6a8c-47f2-a98c-0be070f0ba0b.png" alt="Overview of the important classes" width="800" height=auto/>




***
Note:

The diagram has been generated using [diagrams.net](https://www.diagrams.net/). Available is e.g. an [online editor](https://app.diagrams.net/), a [desktop application](http://get.diagrams.net/) and a [VSCode extension](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio).