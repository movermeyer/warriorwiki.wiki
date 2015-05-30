# Introduction
Taking regular backups is important to mitigate a number of issues.

### Catastrophic Hardware Failure
This is when your hardware is no longer operational for some reason.
Examples of this:
* Hard drive crash
* Natural Disaster
* Hardware seizure by adversary/authority
* Host bankruptcy

### File Corruption
This is when your hardware is fine, but something has corrupted the data.
Examples of this:
* Malicious users
* Malware
* Ransomware

It's important to note that simply having redundant online storage is not enough. Redundancy only accounts for some of the hardware failure issues, but does nothing for file corruption.

One must also keep 'offline', remote backups to be safe. Further, one must periodically test your backups to ensure that you are able to restore from them in case of an emergency.

# Things to Backup at The Warrior Wiki

At _The Warrior Wiki_, we have several categories of data to backup.

* The MySQL database
* User uploaded files
* The installation code
* The installation documentation

### The MySQL database
The MySQL database is the heart of the wiki. It contains the contents and history of the wiki's pages. 

It also contains data that is a security concern. For example, it contains the hashed passwords of users. Therefore it is important that the backups are stored securely.

We regularly make backups of the MySQL database, which we encrypt and upload to Amazon S3. A copy of the encryption key must be kept offline in a safe and secure location.

## User uploaded files
User uploaded files are all the documents and images that have been uploaded to the wiki. 

We regularly make backups of all the uploaded files, compressed and encrypted and uploaded to Amazon S3. This should not be the same key used for the backup of the database. A copy of the encryption key must be kept offline in a safe and secure location.

Amazon S3 also has the ability to do [bucket versioning](https://docs.aws.amazon.com/AmazonS3/latest/dev/Versioning.html). This makes each modification of each object in the bucket create a new version of the object. That way you can restore the objects in cases where they get corrupted. By configuring [Object Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/dev/object-lifecycle-mgmt.html), you can configure old versions to be periodically deleted or moved in [Amazon Glacier](https://aws.amazon.com/glacier/). This strategy could be an alternative backup strategy, but it only really addresses the "File Corruption" issue, and it makes it more difficult to migrate out of AWS.

##The installation code
These are the files required to rebuild The Warrior Wiki.

These are stored in [a GitHub repo](https://github.com/movermeyer/warriorwiki).

##The installation documentation
These are the documents that you are reading right now.

These are stored in [a GitHub repo](https://github.com/movermeyer/warriorwiki).

# Creating Backups

# Verifying the Backups were Created

# Verifying the Backups are Valid

# Restoring from Backup

# Other Notes
## Reliance on Amazon S3
Throughout this document, we have made heavy use of Amazon S3. One could ask whether this is too risky, considering that a failure of Amazon S3 could compromise the Confidentiality/Integrity/Availability of our data.

In the future, this reliance will have to mitigated.