# Apache Tomcat 7 Setup

### Method - I : Apt Installation

This method is easy, but you will get repository version .
Check Jdk before installing tomcat.

If not exists
`sudo apt-get install openjdk-7-jdk`

Install tomcat 7 and other packages
`sudo apt-get install tomcat7 tomcat7-docs tomcat7-examples tomcat7-admin`

Configure username and password to manage tomcat
`/etc/tomcat7/tomcat-users.xml`

```
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="codezarvis" password="password" roles="manager-gui,admin-gui"/>
```

### Method-II : Manual Installation

Install JDK 7 before installing tomcat.
`sudo apt-get install openjdk-7-jdk`

Download Apache Tomcat to EC2-Instance
`wget http://archive.apache.org/dist/tomcat/tomcat-7/v7.0.54/bin/apache-tomcat-7.0.54.tar.gz`

Extract the tar file and  move to  : `/usr/local/ directory`.
```
tar -xvf apache-tomcat-7.0.54.tar.gz
sudo mv apache-tomcat-7.0.54 /usr/local/
```

Configure username and password to manage tomcat (tomcat-users.xml)

```
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="codezarvis" password="password" roles="manager-gui,admin-gui"/>
```

### Register as service

Create a new file tomcat754 in `/etc/init.d/`
Change CATALINA_HOME value according to path of the Tomcat directory
```
#!/bin/bash
export CATALINA_HOME=/usr/local/apache-tomcat-7.0.54
PATH=/sbin:/bin:/usr/sbin:/usr/bin
start() {
sh $CATALINA_HOME/bin/startup.sh
}
stop() {
sh $CATALINA_HOME/bin/shutdown.sh
}
case $1 in
start|stop) $1;;
restart) stop; start;;
*) echo "Run as $0 <start|stop|restart>"; exit 1;;
esac
```

Change the service file permission.
`sudo chmod 755 /etc/init.d/tomcat754`

Just start the service .
`sudo /etc/init.d/tomcat754 start`