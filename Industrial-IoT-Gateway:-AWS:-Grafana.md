# What is [Grafana](https://grafana.com/)?

Grafana allows you to query, visualize, alert on and understand your metrics no matter where they are stored. Create, explore, and share dashboards with your team and foster a data-driven culture.

>[[/images/aws/aws_grafana_01.jpg | width=500px]]

By the time of this tutorial, those were the officially supported data sources:
* AWS CloudWatch
* Azure Monitor
* Elasticsearch
* Google Cloud Monitoring
* Graphite
* InfluxDB
* Loki
* Microsoft SQL Server (MSSQL)
* MySQL
* OpenTSDB
* PostgreSQL
* Prometheus
* Testdata

You may also check [Grafana's plugins](https://grafana.com/grafana/plugins) and also third party programs to link it with other types of DBs (by your own responsibilities).

# Creating RDS Database (PostgreSQL)

We chose to use [PostgreSQL](https://www.postgresql.org/) between those offered by [Amazon RDS](https://aws.amazon.com/pt/rds/) options.

To create a PotgresSQL using AWS, we recommend you to follow [this](https://aws.amazon.com/pt/getting-started/hands-on/create-connect-postgresql-db/) tutorial if you are not familiar with it. There, you'll learn how to create it and how to connect using a Client, like [PGAdmin](https://www.pgadmin.org/).

# Create EC2 Instance

### Create a Key Pair.
To create it, go to the COMPUTE menu and select the EC2 option, then click on **Key Pairs**.

>[[/images/aws/aws_ec2_01_keypairs.png | width=500px]]

Insert a name to the new Key Pair and lick on **Create**.

### Creating an AWS EC2 Ubuntu
Go to the COMPUTE menu and select the EC2 option, than click on **Instances**, than **Launch Instance**.
>[[/images/aws/aws_ec2_03_create_instance.png | width=500px]]

Now you've to select the desired OS image. Mark the option "Free tier only", if you don't want to pay for your test, and filter for "Ubuntu", than select the desired version.
>[[/images/aws/aws_ec2_04_create_instance.png | width=500px]]

For the type of virtual machine that you want your system to run, we also advise you to go for the "Free tier eligible" option and click on **Review and Launch**.
>[[/images/aws/aws_ec2_05_create_instance.png | width=500px]]

If you don't want to change anything, just click **Launch**.
>[[/images/aws/aws_ec2_06_create_instance.png | width=500px]]

Select the existing key pair that we created before, mark the checkbox and click **Launch Instances**
>[[/images/aws/aws_ec2_07_create_instance.png | width=500px]]

Wait for its status to change to "Running" and you can access using the public IP.
>[[/images/aws/aws_ec2_08_create_instance.png | width=500px]]

### Connect to EC2 using SSH ([VSCode](https://code.visualstudio.com/))
Remember the **myGrafana.pem** that you've downloaded before? Now it is time to use it.

Using your terminal, move it from Downloads to `/username/.ssh/myGrafana.pem`, and change its permissions with `chmod 400 ~/.ssh/myGrafana.pem` or you may get that your permissions are too open and you won't be able to login using ssh.

Open your ssh configuration file with VSCode and add:
```
Host EC2Grafana
  HostName 54.your.public.ip
  User ubuntu
  IdentityFile /Users/username/.ssh/myGrafana.pem
```

Now you can connect normally using ssh with vscode.

# Installing Grafana

You just need to follow the steps [here](https://grafana.com/docs/grafana/latest/installation/debian/).

If you really want to follow our steps without reading the official website, this is what we did:
### To install the latest OSS release:
```
sudo apt-get install -y apt-transport-https
sudo apt-get install -y software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
```
Add this repository for stable releases:
```
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list 
```
After you add the repository:
```
sudo apt-get update
sudo apt-get install grafana
```
### Start the server
```
sudo systemctl daemon-reload
sudo systemctl start grafana-server
sudo systemctl status grafana-server
```
Configure the Grafana server to start at boot:
```
sudo systemctl enable grafana-server.service
```
## Change Inbound Rules

To connect to your grafana form a remote computer you'll need to change your server's Security Groups configuration.
>[[/images/aws/aws_ec2_09_change_inboud.png | width=500px]]

Scrowdown and click on "Edit inbound rules".
>[[/images/aws/aws_ec2_10_change_inboud.png | width=500px]]

Now click "Add Rule" and configure it for Custom TCP, port 3000 and, for Source Type, you can chose "Anywhere" or "My IP" so only you'll be able to access it.
>[[/images/aws/aws_ec2_11_change_inboud.png | width=500px]]

Finally should be able to access Grafana at this point. Just go to your browser, type the EC2 instance `public IP:3000`.
>[[/images/aws/aws_ec2_12_grafana.png | width=500px]]