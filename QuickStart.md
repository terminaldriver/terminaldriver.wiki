# Quick Start
## Prerequisites
* Java JDK
* Apache Maven
* TerminalDriver jar in your local maven repository (see [Build](Build))

## Set Up Project
### Create a new folder for your project

### Create a new project with maven
```
mvn -B archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=com.mycompany.app \
  -DartifactId=my-test
```

### Replace the dependencies section in the pom.xml with:

```xml
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.12</version>
      <scope>test</scope>
    </dependency>
	<dependency>
    	<groupId>com.terminaldriver.tn5250j</groupId>
	    <artifactId>terminaldriver-tn5250j</artifactId>
    	<version>0.0.1-SNAPSHOT</version>
	</dependency>
	<dependency>
		<groupId>org.projectlombok</groupId>
		<artifactId>lombok</artifactId>
		<version>1.16.8</version>
		<scope>provided</scope>
	</dependency>    
  </dependencies>
```

### Open AppTest.java
The file is under src/test/java/com/mycompany/app

Replace the contents of the source file with the following.  Make sure the package is correct, and the host name and userid and password are correct.

```java
package com.mycompany.app;

import org.junit.Test;

import com.terminaldriver.tn5250j.TerminalDriver;
import com.terminaldriver.tn5250j.obj.ScreenTextBlock;

/**
 * Unit test for simple App.
 */
public class AppTest {

	@Test
	public void testApp() throws Exception {

		final TerminalDriver driver = new TerminalDriver();
		try{
			driver.connectTo("MyIBMiHost", 23);
			driver.findFieldById(1).setString("USERID");
			driver.findFieldById(2).setString("PASSWORD");
			driver.keys().enter();
			driver.waitForScreen(5000);
			driver.waitForInputNotInhibited(2000);
			driver.dumpScreen();
		}finally{
			driver.close();
		}
	}
}
```

### Run the test
One of the best ways to run the test is within an IDE such as Eclipse.  However, you can run the test from the command line with:

```
mvn -Dtest=com.mycompany.app.AppTest test
```

### View results
You should see a screen dump of the first page that appears after logon