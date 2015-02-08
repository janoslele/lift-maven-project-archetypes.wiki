### Overview:
If you want to set up Lift web applications using Maven as their build tool this project might be for you.

This is a Maven archetype project. Maven archetypes are basically templates that allow you to create concrete Maven projects based on them. In the branches you'll find different Lift Maven project configurations which will generate different kind of Lift projects.

### Usage:
1) Clone this project

2) Select the branch that contains the Lift Maven project configuration that you'd like to use

3) Run mvn install to install the archetye in your local archetype catalog (~/.m2/archetype-catalog.xml)

4) Start creating Lift application using the installed archetype


+1) The generated Lift Maven projects will be located in the target directory (in their own (sub)directories). You can copy these directories anywhere and then all you need to do is importing them into your IDE.


Also, if you need further Lift project setups, you can easily extend/modify the existing archetypes by changing the source files in src/main/resources (e.g. adding further Maven dependencies, and/or removing others from src/main/resources/archetype-resources/pom.xml, etc.) and then all you need to do is executing mvn install and you can start creating your Lift Maven applications based on these new archetypes.


Note:
You'll find an Eclipse launch file in the top level directory (generate-lift-maven-project.launch)
 to make step (4) as easy as a click of a button. Just run it and it will ask for the groupId, artifactId, package, projectName, etc. of the new Lift project to be generated and then generates the project. Note that you'll need to set up your Eclipse project using the [groupdId].[archetypeId] name pattern for this to work as the launch file has a reference to the project itself. Otherwise you'll probably need to update the 'run configuration' (that is specified in the launch file).


Alternatively you can do this step manually by executing: [mvn archetype:generate](http://maven.apache.org/archetype/maven-archetype-plugin/generate-mojo.html)

The details of the archetype that you need to use when creating concrete Lift Maven projects can be found in the main pom.xml (top level directory of this archetype project). This pom.xml determines the groupId, artifactId and version when the archetype itself is installed. Alternatively you can look up the archetypes that are available in your local archetype catalog in ~/.m2/archetype-catalog.xml.