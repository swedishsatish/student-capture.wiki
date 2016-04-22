# Github #
GitHub was already chosen by the project to facilitate the Version Control. The decision has been made to use only one git repository with separate Development and Production branches.

Taking into account the fact that not everyone is experienced with Git, we have decided to institute a permission hierarchy into the repository. More specifically, the Production branch will be "protected", meaning that only a certain member of the Git/deploy/QA chapter will be able to merge the Development with Production. 

Since we are using a single repository with several branches, it has been agreed upon that development will be done in branches with stuff divided into packages. These packages will in the hierarchy be listed under src/main/java/studentcapture/. According to spring workings, the files in the config package decide which main class is run and the idea is that when maven runs this project, it builds and links everything to create a single output. 

This system IS confusing if you are unfamiliar with Maven and Spring, so ask if something is unclear. In intelliJ, creating new packages is as simple as right clicking on the Java folder and creating one. In Eclipse the process is a bit more complex; create a new package manually in the src/main/java folder and name it studentcapture.CLASSNAME. 

# Maven #
Maven is a tool for automating the building of software. The main purpose of Maven is to build Java projects but maven plugins exists for other languages such as C/C++, PHP, Ruby and Scala. We only made the spike on Maven using Java. Here are some reasons why we suggest Maven should be used in the project.

* Regressionstests runs every time the system is compiled. 
* Easy to handle dependencies. An example of this can be that we use Junit 4.12. If this is specified in the Maven project, Maven will download the right Junit version when the project is building.
* Maven works on the two big IDE’s Intellij and Eclipse. 

# DeployHQ #
DeployHQ is a third-party tool that allows for easier deployments. It configures to upload the files from a repository when a user chooses to deploy. For those unaware, code deployment is the automated practice of moving code from one place to another. Deployment is very important.

# Travis CI #
Is a third party code inspection software that runs the built in unit tests of the development-branch every time a push is made. If the tests fail, a little switch in the project readme is flipped to indicate this. The purpose of Travis CI is to give incentive not to push broken code onto the repository.

# Workflow #
During the project course, every user contributes code to a development branch. Once a sprint is over, a snapshot is taken of the finalised development branch, copied over to the production branch and then deployed to the production environment. 

Access is centralised, meaning a specialised guild will be in charge of code deployment from development to production. Put simply, the repository will be structured into two main branches, a development branch and a protected production branch.

# Maven guides #

[This](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) guide shows how to install Maven and create a basic Maven project in the command line. We have created guides for both Eclipse and Intellij.

# IntelliJ, import project from github #
1. New Project -> Project from Version Control -> Git
2. Wait for project to be downloaded.
3. File -> Project Structure and specify SDK/JDK (1.8)
4. Rightclick on the project -> Add Framework Support
5. Choose Maven
6. Done


# Eclipse, import project from github #

1. File -> Import -> Maven -> Check out Maven Projects from SCM
2. Find more SCM-connectors in the m2e Marketplace 
3. Search eGit and install it
4. Restart eclipse. (Eclipse should force you to do this)
5. File -> Import -> Maven -> Check out Maven Projects from SCM
6. SCM URL should have choosen Git automatically. 
7. Take the project git URL from github and paste it in. 
8. Done






