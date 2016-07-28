In the previous section we learnt [how to create a controller](https://github.com/commerceboard/geemvc/wiki/Your-first-Controller). Now that geeMVC has found our controller and has executed our method handler, we want to send some content to the user. For this we returned the string `forward: hello-world`. 

Lets continue with a concrete example by creating a JSP page:

**hello-world.jsp**

```html
<h1>Hello World</h1>

<p>It worked!</p>
```

In your Java-IDE it should look something like this:
![JSP Page](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/jsp-page.png)

> "Hang on" you say, "how does geeMVC know which file to load when we have only specified 'forward: hello-world'" and not 'forward: hello-world**.jsp**'?

***
Want to find out more about JSP pages? [Then check this out](http://www.journaldev.com/2021/jsp-example-tutorial-for-beginners#jsp-overview).
