Welcome to the tuxorm wiki!
## Maven
```xml
   <repository>
      <id>kingtux-repo</id>
      <url>https://repo.kingtux.me/repository/maven-public/</url>
    </repository>
       <dependency>
         <groupId>me.kingtux</groupId>
         <artifactId>tuxorm</artifactId>
         <!---Make sure you use Latest Version!-->
         <version>1.0-SNAPSHOT</version>
         <scope>compile</scope>
       </dependency>
```
## Gradle
```
repositories {
  maven { url 'https://repo.kingtux.me/repository/maven-public/' }
}
dependencies {
   compile "me.kingtux:tuxorm:1.0"
}
```
