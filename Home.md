Welcome to _The Warrior Wiki_ Installation wiki.

#Introduction
At first you may find it silly that a wiki would require a separate wiki. However this wiki serves a different purpose.

Should _The Warrior Wiki_ need to be rebuilt from scratch for whatever reason, it should be able to be rebuilt from scratch.

This wiki serves as the store of all information related to the deployment of _The Warrior Wiki_. 

So without further adieu...

# Installation and Deployment
## Prerequisites
For the deployment of _The Warrior Wiki_ you will need the following ready:
* A Linux Box (This guide will assume Ubuntu, but any sufficiently modern flavour will work)
* An Amazon AWS account
* A domain name ('warriorwiki.ca', through [namecheap](https://www.namecheap.com/))
* A Certification Authority subscription (purchased through [namecheap](https://www.namecheap.com/))

### Preparation of the Linux machine
#### Required packages
* Docker (docker-io)

#### Preparation of the Amazon S3 bucket
1. Log into your Amazon AWS account.
1. Create a bucket that will hold all files uploaded to the wiki ('files.warriorwiki.ca')
1. Open "Security Credentials" and create a new user that the mediawiki instance will use for its access. ('mediawiki')
1. Attach the policy found in [s3_policy.txt](https://github.com/movermeyer/warriorwiki/blob/master/s3_policy.txt) to the user. This restricts the user to only have access to the single bucket. Make sure to modify the policy to match the name of the bucket you just created.

## Mount the S3 bucket as a partition
See the [Mounting S3 on your filesystem](https://github.com/movermeyer/warriorwiki/wiki/Mounting-S3-on-your-filesystem) for instructions on getting the S3 bucket mounted as a partition.

## Verify the security of Nginx configuration
Make sure that [nginx.conf](https://github.com/movermeyer/warriorwiki/blob/master/docker/nginx.conf) is still secure by modern standards. [Mozilla's Secure Server Side TLS Generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/) may be useful.

## Generate the TLS Certificate
**Please make sure to do some research into the latest best methods for generating secure certificates. This section is only meant as a brief reference to get you on the right track.**

Generate a private key

    openssl genrsa -out /etc/ssl/localcerts/warriorwiki.ca.key 4096

Make it only readable by root

    chmod 400 /etc/ssl/localcerts/warriorwiki.ca.key

Generate a certificate request

    openssl req -new -days 365 -nodes -out /etc/ssl/localcerts/warriorwiki.ca.csr -key /etc/ssl/localcerts/warriorwiki.ca.key

Get the certificate request signed by your CA. Move the resulting file to **/etc/ssl/localcerts/warriorwiki.ca.cst**

## Building the Docker Image
Clone the repo.

    git clone https://github.com/movermeyer/warriorwiki.git
Navigate to the 'docker' folder.

    cd warriorwiki/docker
Build the image.

    docker build --no-cache -t warriorwiki .
We use the `--no-cache` option to ensure that you have the latest versions of all packages for security purposes.

## Importing an existing MySQL Database
When restoring a database from a backup, we use the official MySQL Docker image.

First, create the directory where you want to store the database ('/usr/local/data/db/').

Then create a secure root password for the new database.

    dd if=/dev/urandom bs=1 count=32 2>/dev/null | base64 -w 0 | rev | cut -b 2- | rev > warriorwiki/private/mysql_pass.txt
    chmod 400 mysql_pass.txt

Start a MySQL container with two volumes:

1. The directory where you want to store the database ('/usr/local/data/db/').
1. The directory containing the backup ('/tmp/restore_backup/')

Command:

    docker run -d --name mysql_restore -v /usr/local/data/db:/var/lib/mysql -v /tmp/restore_backup/:/bak -e MYSQL_ROOT_PASSWORD=\`cat warriorwiki/private/mysql_pass.txt\` -e MYSQL_DATABASE=warriorwiki -d mysql

Next, run the command to restore the database.

    docker exec -i -t mysql_restore bash -c "mysql -u root --password=\`cat warriorwiki/private/mysql_pass.txt\` warriorwiki < /bak/wiki-2015-05-30.sql"

The database backup has been restored to /usr/local/data/db on the host.
Now destroy the container.

    docker stop mysql_restore && docker rm mysql_restore

## Deploying the MySQL Database Container
Deploy MySQL Docker container according to [their instructions.](https://registry.hub.docker.com/_/mysql/)

    docker run --name mysql -v /usr/local/data/db:/var/lib/mysql -d mysql

## Prepare the Mediawiki volume
**Note: I'm not very happy with the way this is currently done. I am especially concerned with how difficult it might be to upgrade the version of Mediawiki.**

Clone my branch of mediawiki
    
    cd /usr/local/
    git clone https://github.com/movermeyer/mediawiki.git
    
Fetch a copy of the 'Vector' skin. Make sure that the skin matches the version of mediawiki in my branch

    cd /usr/local/mediawiki/skins
    wget https://extdist.wmflabs.org/dist/skins/Vector-REL1_24-4f17ccc.tar.gz -O Vector.tar.gz
    tar xvfz Vector.tar.gz


## Deploying the Mediawiki Container
Deploy the warriorwiki docker image:

Link it to:
* mysql container, 

Mount as volumes:
* The mediawiki branch clone 
* The directory containing the TLS certificates
* The `images` directory of the S3 partition.

Don't forget to specify the MySQL password as an environment variable.

    docker run -d -p 80:80 -p 443:443 -v /usr/local/mediawiki:/src/mediawiki -v /etc/ssl/localcerts:/etc/ssl/localcerts --link mysql:mysql -e MYSQL_PASSWORD=\`cat warriorwiki/private/mysql_pass.txt\` --name=warriorwiki warriorwiki

Open port 80 and 443 to the outside world according to your firewall rules.

## Set the DNS names
Make sure to set the DNS records of each of the following subdomains:
* /
* www
* files

## Success!

Visit [The Warrior Wiki](https://warriorwiki.ca)!