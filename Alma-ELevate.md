**Summary:** This document shows the process of upgrading from Centos 7 to Rocky 8 when a PostgreSQL database is installed on the system and being used for metadata indexing.

**Reference:** https://wiki.almalinux.org/elevate/ELevate-quickstart-guide.html

**Note:** If PostgreSQL is not being used for metadata indexing, all of the PostgreSQL steps can be skipped. We are running all of the commands listed as the root user

## Instructions

1. Stop LOCKSS and PostgreSQL

```
# systemctl stop lockss
# systemctl stop postgresql-14
```

2. Disable LOCKSS and PostgreSQL to keep them from restarting during a reboot (the system will restart several times during this process)

```
# systemctl disable lockss
# systemctl disable postgresql-14
```   

3. Update the system (system is currently Centos7)

```
#yum update -y
```

**Important Note:** If the LOCKSS Daemon was updated during the update process, it is important to stop the service once again with "systemctl stop lockss"


4. Install the Alma ELevate repository and the Alma ELevate packages. The first package being installed contains the binaries to run the upgrade process, and the second contains the metadata for Rocky 8

```
# yum install -y http://repo.almalinux.org/elevate/elevate-release-latest-el7.noarch.rpm
# yum install -y leapp-upgrade leapp-data-rocky
```

5. Run the ELevate "preupgrade" script

```
# leapp preupgrade
```

6. The preupgrade script will create a file which contains questions that need to be answered. The log may show additional questions that need to be answered, but the following answers are the most commonly needed.

```
# rmmod pata_acpi
# echo PermitRootLogin yes | sudo tee -a /etc/ssh/sshd_config
# leapp answer --section remove_pam_pkcs11_module_check.confirm=True
```

**Important Note:** If you are presented with multiple questions that the above commands do not satisfy, please refer to the FAQ at https://wiki.almalinux.org/elevate/ELevate-frequent-issues

7. Run the upgrade script and reboot the system when it completes

```
# leapp upgrade
# reboot
```
**Important Note:** The system will boot into a new GRUB entry named ELevate-Upgrade-Initramfs. Upon booting, the upgrades will continue and may take several minutes to complete. You can only monitor the progress of this portion in the console. The system will automatically reboot after this completes

8. Gain root access, then disable native Rocky PostgreSQL module that comes with Rocky 8. We must disable the native Rocky module because it conflicts with the PostgreSQL repository from the PostgreSQL Group.

```
# dnf -y module disable postgresql
```

9. Reinstall the PostgreSQL server and contrib packages (they do not survive the upgrade process). We are using PostgreSQL 14.

```
# dnf install -y postgresql14-server postgresql14-contrib
```

10. If your original PostgreSQL data directory is installed in a non-standard location, rename the new /var/lib/pgsql directory, and then point your new PostgreSQL installation at it with a symbolic link. (our database lives under /cache0/)

```
# mv /var/lib/pgsql /var/lib/pgsql.14.orig
# ln -s /cache0/pgsql/ /var/lib/pgsql
```

11. Enable and start PostgreSQL (MUST BE DONE BEFORE STARTING LOCKSS)

```
# systemctl enable postgresql-14
# systemctl start postgresql-14
```

12. Enable and start LOCKSS 

```
# systemctl enable lockss
# systemctl start lockss
```
