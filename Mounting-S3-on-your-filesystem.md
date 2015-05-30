# Introduction
Amazon S3's nearly infinite storage, high-availabilty and reasonable prices make it ideal for hosting the files that users upload to the wiki.

It seems the most reliable way to allow the wiki to store uploaded files in S3 is to mount the S3 bucket as a partition. 

# Acknowledgements
This guide was originally based on [this page](https://www.mediawiki.org/wiki/User:Chillum/Integration_with_S3), but had to be updated for modern versions of the software. I ended up using the instruction [found here](https://fullstacknotes.com/mount-aws-s3-bucket-to-ubuntu-file-system/)

# Installation
## Build s3fs from source
1. Modify the [s3fs_install.sh script](https://github.com/movermeyer/warriorwiki/blob/master/s3fs_install.sh) so that it points to the [latest released version of s3fs](https://github.com/s3fs-fuse/s3fs-fuse/releases). 
1. Run the script
    ./s3fs_install.sh script