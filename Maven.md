# POM management

Create a parent pom to move things like the plugins, pluginManagment and dependencyManagement sections

> http://maven.apache.org/guides/introduction/introduction-to-the-pom.html#Project_Inheritance

Use dependency management imports to modularise your dependencyManagment section


# Continuous Security with OWASP's Dependency Check Maven Plugin

> http://blog.lanyonm.org/articles/2015/12/22/continuous-security-owasp-java-vulnerability-check.html

# Maven Encrypting Passwords

> http://blog.sonatype.com/2009/10/maven-tips-and-tricks-encrypting-passwords/#.VpdMbfl97IU

# Apache Maven PMD Plugin

> https://maven.apache.org/plugins/maven-pmd-plugin/


# Codehaus Sonar

> http://www.sw-engineering-candies.com/blog-1/comparison-of-findbugs-pmd-and-checkstyle
> http://www.sonarqube.org/

# Run Grunt & Bower tasks during Maven build

> http://o.zasadnyy.com/blog/maven-grunt-bower/


# command
> mvn archetype:create-from-project
> mvn archetype:update-local-catalog
> mvn install


# maven war plugin

     <plugin>
        <artifactId>maven-war-plugin</artifactId>
        <version>3.2.0</version>
        <configuration>
          <archiveClasses>true</archiveClasses>
        </configuration>
      </plugin>

