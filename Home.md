Welcome to the freeboard-bahmni wiki!

This repo is a fork from [freeboard](https://github.com/Freeboard/freeboard) with below customizations.

* Added a plugin which fetches JSON report data from Bahmni.
* Added [freeboard-c3-widget](https://github.com/someones/freeboard-c3-charts/).
* Added [freeboard-table](https://github.com/daleroy1/freeboard-table).

#### Prerequisite 
As mentioned above it works with the JSON from bahmni reports, you will need to enable the JSON reports. For this you will need to build the bahmni-reports.war from [json-reports](https://github.com/bahmni/bahmni-reports/tree/json-reports) branch and deploy it. It is not included in master as of now.
Below are the steps to do it in your local vagrant box. Assuming you have bahmni running on `192.168.33.10`.

```
# Check out the `json-reports` branch of bahmni-reports.
git checkout json-reports

# Build the war using maven.
mvn clean install -DskipTests

# Copy it to  vagrant machine.
scp target/bahmnireports.war vagrant@192.168.33.10:/tmp

# Ssh to the vagrant box
ssh vagrant@192.169.33.10

# Deploy the war file
sudo su
cd /opt/bahmni-reports
mv bahmni-reports bahmni-reports-bkp
mkdir bahmni-reports
cd bahmni-reports
mv /tmp/bahmnireports.war .
jar -xf bahmnireports.war
rm bahmnireports.war
chown -R bahmni:bahmni *
service bahmni-reports restart
```
To get JSON format reports you need to send `responseType` parameter as `application/json`.

#### Installation and usage:-
This can be run with Python Simple HTTP Server. 
 