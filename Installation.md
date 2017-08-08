Prefered way to install the library is to use dedicated dependency manager, like Maven or SBT. At first, you have to identify version that you want use. Currently most reasonable idea is to install most recent version.

List of versions can be found [HERE](https://mvnrepository.com/artifact/com.github.mkorman9/scala-dynamodb-mapper)
Selected version will be identified by SELECTED_VERSION tag in examples.

To use the library with Maven, you have to add the following entry in your pom.xml
```
<dependency>
    <groupId>com.github.mkorman9</groupId>
    <artifactId>scala-dynamodb-mapper</artifactId>
    <version>SELECTED_VERSION</version>
</dependency>
```

To use it with SBT you have to add following line in your build.sbt
```
libraryDependencies += "com.github.mkorman9" % "scala-dynamodb-mapper" % "SELECTED_VERSION"
```

If you don't use any dependency management system, signed jar for every version can be downloaded from mvnrepository.com linked above. 