**Summary:** This document shows the process of overcoming common errors that we experienced while upgrading from Centos 7 to Rocky 8. Our system is using PostgreSQL 14 for Metadata indexing. The commands within this document are being run as the root user.

**Reference:** https://wiki.almalinux.org/elevate/ELevate-quickstart-guide.html

1. PostgreSQL repo errors when running the preupgrade process

The PostgreSQL repo has been updated and the GPG key has been changed. In order to fix this, we had to remove the old repo, and then reinstall it.

```
# rpm -qf /etc/yum.repos.d/pgdg-redhat-all.repo
  pgdg-redhat-repo-35.0-40PGDG.noarch
# yum remove pgdg-redhat-repo-35.0-40PGDG.noarch
# $ sudo yum install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```

2. At least X MB more space needed on the filesystem

Error message reads
```
Error Summary
-------------
Disk Requirements:
   At least 1044MB more space needed on the / filesystem
```
To fix this error, we must increase a Leapp environment variable. It is best to increase the variable at a system level, instead of at a user level. 

Add the following line to /etc/profile.d/local.sh

```
LEAPP_OVL_SIZE=3000
```

Restart current shell by signing out/in, or run "bash". Now re-run the upgrade and it should complete without throwing errors regarding space in the / partition


3. System fails to boot after "successful" upgrade. System boots into recovery mode

If you are running a system that contains raid devices, you may need to comment out the mount points in /etc/fstab. There will be error messages regarding which storage devices "cannot be found", but it may be hard to find them in the console output. We had to comment/remove these mount points from /etc/fstab, gather information regarding the storage devices, and recreate the mount points in /etc/fstab.

4. Specific Java packages not found during preupgrade process.

We had Java package installed that was not needed and was keeping the preupgrade process from completing. The package was javapackages-tools.noarch. To save time, I simply did the following

```
yum remove java*
```

After the upgrade, I replaced the openjdk packages with 
```
dnf install java-1.8.0-openjdk-headless java-1.8.0-openjdk-devel java-1.8.0-openjdk
```

