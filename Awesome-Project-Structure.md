# Explaining the Structure of an AWESOME Project
In Eclipse, one wishes to create a Java application first defines a Java project. A Java project is a container for the different Java elements that constitute the Java application. Similarly, one interested in implementing a composite AWESOME weaver first creates an AWESOME project. In this document we explain the structure of an AWESOME project. In the explanation we refer to the structure of an example AWESOME project, the one implementing the COOLAJ weaver. COOLAJ is a composite weaver for the AspectJ and COOL AOP languages.

Following, is a figure showing the structure of the COOLAJ project. Afterwards, several observations are made.  
![](https://github.com/OpenUniversity/AOP-Awesome-Legacy/blob/master/resources/awproj.JPG)

* An AWESOME project is an Eclipse Java project with AspectJ nature (i.e., an AspectJ project).
* The name of the project should be **awesome.<composite_weaver_name>**. Choose a short and concise name for the weaver.
* The package **awesome.platform** exists in all AWESOME project. It contains AWESOME and AspectJ infrastructure types.
* A separate package should be defined for each aspect mechanism. It should have the name **<project_name>.<mechanism_name>mech**. In the figure we see two such packages, one for the AspectJ aspect mechanism (*.ajmech) and one for the COOL mechanism (*.coolmech).
* A **build.xml** ant file should exist. The file should package the project into a single JAR and place it in the <project_name>.out directory. The JAR should be named <project_name>.jar. As a reference, here is the content of the COOLAJ build.xml:
```
<project name="awesome.coolaj">
	<property name="classes.dir" value="bin"/>
	<property name="jar.dir" value="${ant.project.name}.out"/>
	
	<target name="clean">
		<delete dir="${jar.dir}"/>
	</target>
	
	<target name="jar">
		<mkdir dir="${jar.dir}"/>
		<jar destfile="${jar.dir}/${ant.project.name}.jar" basedir="${classes.dir}"></jar>
	</target>
</project>
```
* Finally, the directory extmodules contains extenral JARS (asm-3.1.jar, commons.jar, jrockit.jar) which are required by each AWESOME project.