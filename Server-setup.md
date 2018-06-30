To configure LocusGpsTracker on the Linux server use the following commands (tested on Amazon EC2 Linux AMI micro instance):

### get root
```
sudo -s
```
### update server
```
yum -y update
```
### create directory for site and set permissions
```
mkdir -p /var/www/gps-tracker
chown -R ec2-user /var/www/gps-tracker/
exit
```

### copy files *.js to /var/www/gps-tracker/
copy files using your favorite file manager (I like Far)

### install node
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
```
restart terminal before next step
```
nvm install 6.11.5
npm i -g pm2
pm2 start /var/www/gps-tracker/server.js
pm2 startup
pm2 save
```
