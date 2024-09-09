For web development, it is ideal for the project to be running inside the container to execute system calls and the FastProtein.jar installed in the container.

To achieve this, you can do the following:

**Clone the Project**
```bash
git clone https://github.com/bioinformatics-ufsc/FastProtein.git
 ```

**For Use with InterProScan (50GB)**

 ```bash
docker run -d -it --name FastProtein -p 5000:5000 -v <full path of FastProtein>/web:/FastProtein/web bioinfoufsc/fastprotein-interpro:latest
 ```

**For Use WITHOUT InterProScan (2.5GB)**

##For web module
*If you want to modify only the web module:*
```bash
docker run -d -it --name FastProtein -p 5000:5000 -v <full path of FastProtein>/web:/FastProtein/web bioinfoufsc/fastprotei:latest
```
**Access the Docker Container**
```bash
docker exec -it FastProtein /bin/bash
```
**Once Inside the Docker Container, execute, the debug mode wills stop the current flask execution and start debug mode:**
 ```bash
root@<containerid>:/FastProtein# ./web/debug.sh
 ```

##For both java and web modules 
```bash
docker run -d -it --name FastProtein -p 5000:5000 -v <full path of FastProtein>:/FastProtein bioinfoufsc/fastprotei:latest
```
**Access the Docker Container**
```bash
docker exec -it FastProtein /bin/bash
```
**Once Inside the Docker Container, give execution permissions:**
 ```bash
root@<containerid>:/FastProtein# mvn clean install
 ```
*Note, there is a build rotine in pom.xml that copies the FastProtein.jar into directory ./bin/FastProtein.jar, this file is not versioned, so don´t forget to call: mvn clean install*


**Web and Java module are independent, so you don`t need to restart Web module after updating Java Module
Open [link http://127.0.0.1:5000](http://127.0.0.1:5000)

This command will stop the execution and start debug mode (which will restart sessions and update the sources).

