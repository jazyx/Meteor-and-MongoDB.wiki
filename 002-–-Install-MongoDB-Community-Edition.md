# [Official Guide](https://docs.mongodb.com/manual/administration/install-community/)


## Steps for Ubuntu
See [https://askubuntu.com/a/884652/426741](https://askubuntu.com/a/884652/426741)
```bash
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -

echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list

sudo apt update
sudo apt-get install -y mongodb-org=4.2.0 mongodb-org-server=4.2.0 mongodb-org-shell=4.2.0 mongodb-org-mongos=4.2.0 mongodb-org-tools=4.2.0

sudo systemctl start mongodb
sudo systemctl enable mongodb
```

Check `/var/log/mongodb/mongod.log` for a line that says:

`[initandlisten] waiting for connections on port 27017`


### Stop
`sudo service mongod stop`

### Restart 
`sudo service mongod restart`

### Start a mongo shell
`mongo`