# Introduction
Amazon S3's nearly infinite storage, high-availabilty and reasonable prices make it ideal for hosting the files that users upload to the wiki.

It seems the most reliable way to allow the wiki to store uploaded files in S3 is to mount the S3 bucket as a partition. 

# Acknowledgements
This guide was originally based on [this page](https://www.mediawiki.org/wiki/User:Chillum/Integration_with_S3), but had to be updated for modern versions of the software. I ended up using the instruction [found here](https://fullstacknotes.com/mount-aws-s3-bucket-to-ubuntu-file-system/)

# Installation
## Build s3fs from source
1. Modify the [s3fs_install.sh script](https://github.com/movermeyer/warriorwiki/blob/master/s3fs_install.sh) so that it points to the [latest released version of s3fs](https://github.com/s3fs-fuse/s3fs-fuse/releases). 
1. Run the script

## Generate the password file
S3FS needs AWS access key id and secret key to work. Create .passwd-s3fs file at ~/.passwd-s3fs with content
    
    <AWS Access Key ID>:<AWS Secret Access Key>
Make sure to make is only readable by owner:

    chmod 400 ~/.passwd-s3fs

## Mount AWS S3 bucket (files.warriorwiki.ca) to file system
    mkdir -p /tmp/files.warriorwiki.ca/s3_cache # To be used as cache for S3FS
    chmod 777 /tmp/files.warriorwiki.ca/s3_cache #TODO: Make sure that this is necessary
    mkdir -p /usr/local/data/files.warriorwiki.ca # To mount to, use any path you want
    s3fs -o allow_other,use_cache=/tmp/files.warriorwiki.ca/s3_cache files.warriorwiki.ca /usr/local/data/files.warriorwiki.ca #We use the `allow_other` flag to allow the docker image to read/write from the mount. TODO: Make sure that this is necessary.