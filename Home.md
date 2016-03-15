Welcome to the CMPUT402W16T1 wiki!

## Running and Development

1. Setup a Cloudera Instance (Currently using 5.6.x)
2. Use IntelliJ IDEA as the IDE, have it default import the Maven dependencies
3. Use IntelliJ to build the JAR file, package all of the dependencies within the JAR
4. Secure copy the entire project contents to the cloudera server (necessary only if depending on external files, like /data/*.osm)
  * Otherwise copy the jar file over to the cloudera server
5. Navigate to the root directory of the project directory
6. Run `hadoop jar <generated_jar_file>`

These steps should work for all three projects (or for the consolidated project after Part 3 deliverables)