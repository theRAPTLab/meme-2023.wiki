Deployment is not officially supported on DigitalOcean (for security reasons), but it is possible.

## I. Deploying by hand: Deploying to DigitalOcean

See [Running `nc-multiplex` on DigitalOcean](https://github.com/netcreateorg/nc-multiplex/wiki) for instructions setting up a droplet by hand.


### Setting up PM2 for MEME on DigitalOcean
Assuming the server has already been set up to run MEME and PM2 is already installed and running previous PM2 processes.

#### 1. Create a start script
```
echo "npm start" > do-start-meme.js
chmod a+x do-start-meme.js
```


#### 2. Activate PM2
```
# 1. Stop any current running pm2 processes
pm2 list                  # assuming `old-service` is running
pm2 delete old-service

# 2. Start the new service
pm2 start do-start-meme.js
pm2 save
pm2 reload all
reboot
...
pm2 list                  # verify it's running
```

---

## II.  Deploying automatically: CI/CD via Terraform and Ansible

> [!NOTE]
> Use this method if you need SSL support.

This manual setup process has been semi-automated.  The "easiest" way to manage a fleet of MEME droplets is to use Terraform and Ansible.

See the following private repos for details on how to define and provision a fleet of **DigitalOcean droplets** with `meme-2023`.
- Terraform Cloud Manager
- Ansible Application Config


### SSL Certificate Renewal

`app-config` should renew Let'sEncrypt certificates on a cron job.  If for some reason that fails and you need to manually renew, use the droplet console to log in and:

```
certbot renew   --config-dir /mnt/letsencrypt_vol/letsencrypt/etc   --work-dir /mnt/letsencrypt_vol/letsencrypt/work   --logs-dir /mnt/letsencrypt_vol/letsencrypt/logs
systemctl reload nginx
```


See also SSL Certificate Expiration: ["Your connection is not private" #1](https://github.com/theRAPTLab/app-config/issues/1)

