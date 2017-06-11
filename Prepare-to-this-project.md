## Download and Install
1. Java 1.8 SE
- Download JAVA SE(http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Eclipse
- Download Eclipse JEE Neon(https://www.eclipse.org/downloads/)
3. Eclipse Plugin
- (Eclipse Menu) Help > Eclipse Marketplace...
  - STS(Spring Tool Suit) 3.8.4
4. Apache Tomcat
- Download Tomcat 8 (http://tomcat.apache.org/download-80.cgi)
- Open Servers view in Eclipse
  - (Eclipse Menu) Window > Show View > Others... > Servers
- Add to Tomcat Server in Eclipse
  - (Eclipse Menu) Window > Preferences > Server > Runtime Environment > Add...
5. Maria DB
- Download MariaDB 10.1 (https://downloads.mariadb.org/)
- Create Database and Insert my data using HeidiSQL
6. Oracle Database 11g Express edition (11gXE)
- Check to Password for SYS, SYSDB
- Default port 8080

## Create a new project
- (Eclipse Menu) New > Spring Framework Legacy > MVC

## Import from Jetbrain, Intellij
- Import or VCS from Github

## Github
- You can do clone from this repository used Gitbash or Github Desktop...
```
git clone https://github.com/Jees7/my-spring-starter.git
```

## Run!
1. Eclipse
- Check `Project Properties > Facet > Run Configuration > Tomcat`
- Run (Run on Server)

2. Intellij
- Edit(Run) Configuration > Add(+) > Tomcat > Local
- Run
