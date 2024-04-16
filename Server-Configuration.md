
## build
```
cd nde-strapi/
npm cache clean --force
npm install
NODE_ENV=production npm run build
```
## restart
```
cd /home/ubuntu
sudo /home/ubuntu/.npm-global/lib/node_modules/pm2/bin/pm2 restart ecosystem.config.js
sudo /home/ubuntu/.npm-global/bin/pm2 restart ecosystem.config.js
```

## show logs
```
cd /home/ubuntu
sudo /home/ubuntu/.npm-global/lib/node_modules/pm2/bin/pm2 logs
sudo /home/ubuntu/.npm-global/bin/pm2 logs

sudo less /root/.pm2/logs/nde-strapi-error.log
```
## get pid (on strapi port 1337)
```
sudo lsof -i :1337
```
## show process path
```
ps aux | grep <PID>
```

**It's running under this: **
```
sudo systemctl status pm2-root.service
```

## systemd file configuration on `/etc/systemd/system/pm2-ubuntu.service`
```
[Unit]
Description=PM2 process manager
Documentation=https://pm2.keymetrics.io/
After=network.target

[Service]
Type=forking
User=ubuntu
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity
Environment=PATH=/home/ubuntu/.npm-global/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/usr/bin:/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/>
Environment=PM2_HOME=/home/ubuntu/.pm2
PIDFile=/home/ubuntu/.pm2/pm2.pid
Restart=on-failure

ExecStart=/home/ubuntu/.npm-global/lib/node_modules/pm2/bin/pm2 resurrect
ExecReload=/home/ubuntu/.npm-global/lib/node_modules/pm2/bin/pm2 reload all
ExecStop=/home/ubuntu/.npm-global/lib/node_modules/pm2/bin/pm2 kill

[Install]
WantedBy=multi-user.target
```
