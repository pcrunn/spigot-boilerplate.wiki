# Introduction

Of course, a Spigot plugin is written in java, so the final file is a JAR file.
To get the JAR of a plugin, you have to build it yourself, I'm not going to give you the JAR of the boilerplate
so you can build it yourself.

To build a jar, you have to either use a build tool like Maven or Gradle, or build it with your IDE's compiler.
In this project, we are using Maven. Have a look at the [pom.xml](https://github.com/pcrunn/spigot-boilerplate/blob/master/pom.xml)

If you've ever worked with HTML, you may recognize this syntax, so you understand how it works. If you never did, that's completely fine!

A build tool is a program that reads your code, and converts it into binary code that machines can understand. Well... Usually, in our case, it builds a jar (which you can open with winrar or any other software), And this jar includes all the files on the main/resources, and a bunch of .class files which are your classes compiled.  

# Actually Building the JAR

I bet you skipped the Introduction because you're bored. But it's important to understand how it works.
To build it, go to the Maven section on IntelliJ IDEA, and double click Lifecycle, then double click package.
![](https://i.imgur.com/X1Rqhy2.png)
And the JAR file will appear at target/spigot-boilerplate-1.0-SNAPSHOT.jar
You can take it and put it on a server and you can finally test it!