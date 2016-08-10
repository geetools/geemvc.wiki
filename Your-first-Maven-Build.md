We have finally reached the stage where we can build our web-application and start the servlet-container. If you have correctly followed all the previous steps, you will be able to open up the wesbite in the browser of your choice.

Lets start by opening up a command-prompt and then entering the following commands:

1. mvn --version (If the command cannot be found re-visit [Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html))
2. cd path/to/project-directory
3. mvn jetty:run

Whether you are using windows or linux, the output should look something like this:

![mvn jetty:run](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/maven_jetty_run.png)

The final line of the output should say `[INFO] Started Jetty Server`.

Now go to your browser and enter the URL: _http://localhost:8080/hello/world_.

You should now see our hello-world website in action!

![Hello World!](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/geemvc-helloworld-success.PNG)

***

Well done! You have completed the _Getting Started_ guide. If you want to learn more about mapping requests to controllers, [read the next section](https://github.com/commerceboard/geemvc/wiki/Mapping-Requests-to-your-Controller).