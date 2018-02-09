Welcome to the freeboard-bahmni wiki!

This repo is a fork from [freeboard](https://github.com/Freeboard/freeboard) with below customizations.

* Few changes in index.html so it can run using bahmni apache server. Why it needs to run with bahmni apache will be explained later.
* Added a plugin which fetches JSON report data from Bahmni.
* Added [freeboard-c3-widget](https://github.com/someones/freeboard-c3-charts/).
* Added [freeboard-table](https://github.com/daleroy1/freeboard-table).

### Prerequisite 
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

### Installation and usage:-
The freeboard server can be run with a simple `python simple HTTP server`. All the request will be made to the bahmni-server in client-side javascript files, so if we are running it as an independent domain it faces CROS issues. We will need to set up to run as the same domain as of the bahmni server.
Following steps needs to be performed:-
* Download the zip of the repo anywhere in the vagrant machine.
```
wget https://github.com/mddubey/freeboard-bahmni/archive/master.zip
unzip master.zip
mv freeboard-bahmni-master freeboard-bahmni
cd freeboard-bahmni
python -m SimpleHTTPServer 8001 &>/dev/null & #This will run the python server in the background without any logs
```
* Add a httpd configuration file as `/etc/httpd/conf.d/freeboard.conf` with contents below. This assumes we will always be running the python server on port 8001. If not changed appropriately. After this restart httpd service.
```
ProxyPass "/freeboard" "http://127.0.0.1:8001"
ProxyPassReverse "/freeboard" "http://127.0.0.1:8001"
```
* You can access freeboard server at https://192.168.33.10/freeboard.

