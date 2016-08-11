You have read that geeMVC is a **Java 8+ MVC framework**, but what is an "MVC framework"?

Lets start with the term _framework_ in the software sense. A framework can be seen as providing the base building blocks of a software application. It sets out clear boundaries between various layers and defines what role each one plays. In the development sense a framework acts like a guideline for developers to follow, thereby ensuring that all parts of the software follow the same paradigm, and as such, aims to keep maintainability high.

A framework _implementation_ like geeMVC provides the tools or building blocks necessary to comfortably build an application with a clear structure that can be followed by the whole development team.

Now lets cover the *MVC* part. First of all MVC stands for:

Abbr.|Name|Description
---|---|---
M|Model|This is usually the domain or service layer and contains the complex business logic and database accesses.
V|View|This is the frontend part. In a Java web application this would usually consist of a JSP or a template and contain HTML, JavaScript and CSS. 
C|Controller|The controller basically controls the flow of the application and takes over the communication between the view and model layers. The controller should not contain any complex business logic or database accesses.

