Coming back to this out of curiosity after the better part of a decade, it was was a challenge to run. On top of being old and dusty, I left it with a lot of "tribal" knowledge. I don't want to give the impression that I'm actively maintaining this, so I'm not going to update the code.

In case I ever want to in the future, the minimum steps to get going:

1. Add a build section to `pom.xml`
    ```xml
     <build>
         <plugins>
             <plugin>
                 <groupId>org.apache.maven.plugins</groupId>
                 <artifactId>maven-compiler-plugin</artifactId>
                 <configuration>
                     <source>7</source>
                     <target>7</target>
                 </configuration>
             </plugin>
         </plugins>
     </build>
     ```
2. Run the following commands to build
    ```bash
    docker run -v $PWD:/usr/src -w /usr/src maven mvn compile
    cd target/classes
    mkdir ~/.portfolio-rebalancer # This is supposed to have a particular format -- there will be an error
    java main
    ```