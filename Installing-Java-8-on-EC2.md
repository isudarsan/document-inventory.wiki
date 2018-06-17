# Installing Java 8 on EC2

Download Oracle Java 8 SDK on EC2 or any Linux or use the below command.

`wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u11-b12/jdk-8u11-linux-x64.rpm`

After the rpm package is downloaded execute the below commands in sequential order.

```
# Install Java 
sudo rpm -i jdk-8u11-linux-x64.rpm  

# Check if the default java version is set to sun jdk 
java -version  

# If not then lets create one more alternative for Java for Sun JDK 
sudo /usr/sbin/alternatives --install /usr/bin/java java /usr/java/jdk1.8.0_11/bin/java 20000  

# Set the SUN JDK as the default 
sudo /usr/sbin/alternatives --config java  

# Verify if change in SDK was done. 
java -version


```
