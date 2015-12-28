
Preface
--
For `shopback/samantha`, but applicable to `shopback/sotong` :P

Cloning and Dependencies
--
#### Setting up homestead

Follow the documentation at http://laravel.com/docs/5.0/homestead to set it up.
A sample copy of our `homestead.yml` as well as `hosts` file configuration can be found in the appendix below.



#### Setting up
```
$local> git clone git@github.com:shopback/samantha.git
$local> cd samantha
$local> composer install
$local> npm install
```

You may need to install `mcrypt` if you're using Mac OSX. Alternatively, ssh into the homestead to do your installation. 
eg: `brew install homebrew/php/php56-mcrypt`




Configuration
--

Currently following files are needed:

1. `config/local/*`
- `config/sensitive.php`

Copy the contents of the following and edit the values in the files accordingly... Development folder will contain memcached.php. **Do not place that in your local folder.**

1. `application/config/development/*` --> `application/config/local/*` 
- `application/config/sensitive.php.sample` --> `application/config/sensitive.php`


Dumping data
--
#### From backup
You may be given a dump to import. If data is missing, you can import directly from the database.

#### Seed ShopilyDB From S3
```bash
$local> pip install awscli
#set up the configuration which include secret key/aws key/region
$local> aws configure 
$local> gulp seed:shopilyDb --time [Y-m-d]
```

#### Directly from database
```bash
$local> composer global require "laravel/envoy=~1.0"
$local> ssh vagrant@127.0.0.1:2222

$homestead> sudo apt-get install pv
$homestead> exit

$local> gulp seed:db --database [database_name] --password [source_db_password]
```




Appendix
--
### homestead.yml
```
ip: "192.168.10.10"
memory: 2048
cpus: 1
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: ~/Code
      to: /home/vagrant/Code
      type: "nfs"

sites:
  - map: sbapi.app
      to: /home/vagrant/Code/salmon/public
    - map: consumer.app
      to: /home/vagrant/Code/samantha
    - map: consumer.app.sg
      to: /home/vagrant/Code/samantha
    - map: consumer.app.my
      to: /home/vagrant/Code/samantha
    - map: consumer.app.ph
      to: /home/vagrant/Code/samantha
    - map: consumer.app.co.id
      to: /home/vagrant/Code/samantha
    - map: starhub.consumer.app.sg
      to: /home/vagrant/Code/samantha
    - map: bcard.consumer.app.my
      to: /home/vagrant/Code/samantha
    - map: globe.consumer.app.ph
      to: /home/vagrant/Code/samantha
    - map: admin.app
      to: /home/vagrant/Code/sotong
    - map: admin2.app
      to: /home/vagrant/Code/shopback/stingray/public


databases:
    - homestead

variables:
    - key: APP_ENV
      value: local
    - key: CI_ENV
      value: local
```

### /etc/host

``` 
##
# Host Database
#
# localhost is used to configure the loopback interface
# when the system is booting.  Do not change this entry.
##
127.0.0.1   localhost
255.255.255.255 broadcasthost
::1             localhost
192.168.10.10 homestead.app
192.168.10.10 consumer.app
192.168.10.10 consumer.app.sg
192.168.10.10 consumer.app.my
192.168.10.10 consumer.app.ph
192.168.10.10 consumer.app.co.id
192.168.10.10 starhub.consumer.app.sg
192.168.10.10 bcard.consumer.app.my
192.168.10.10 globe.consumer.app.ph
192.168.10.10 admin.app
192.168.10.10 sbapi.app
```