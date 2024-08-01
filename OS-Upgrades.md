# TL;DR

> **CentOS 6, CentOS 7, CentOS 8, CentOS Stream 8, RHEL 7, (and soon Oracle Linux 7), have all reached end-of-life and are no longer receiving security updates. LOCKSS 1.x users who wish to migrate to LOCKSS 2.x _on the same host_ must upgrade to an actively-supported operating system in the RHEL 8 or RHEL 9 family, such as Rocky Linux 8 or 9, AlmaLinux OS 8 or 9, Oracle Linux 8 or 9, or RHEL 8 or 9.**

# Introduction

Many LOCKSS 1.x users are running an operating system in the RHEL 7 family (largely CentOS 7, but also Oracle Linux 7 and RHEL 7), or other operating systems in the CentOS family (such as CentOS 6, CentOS 8, or CentOS Stream 8). These operating systems have all reached end-of-life and are no longer receiving security updates. (Oracle Linux 7 has a reprieve until December 2024, but should be included in this list of end-of-life operating systems.)

[Migrating from LOCKSS 1.x to LOCKSS 2.x](https://docs.lockss.org/en/latest/migration/index.html) can be in done in [one of two scenarios](https://docs.lockss.org/en/latest/migration/overview.html#migration-scenario):

*   Provisioning a new host for LOCKSS 2.x ([recommended](https://docs.lockss.org/en/latest/migration/overview.html#new-host-recommended)), which can then use almost any flavor of Linux, including actively-supported operating system in the RHEL 8 or RHEL 9 family, but also options new to the LOCKSS ecosystem such as Ubuntu, Debian, Fedora Linux, and more,

*   Or co-installing LOCKSS 1.x and LOCKSS 2.x on the same host, **which requires upgrading the operating system to an actively-supported operating system in the RHEL 8 or RHEL 9 family, such as Rocky Linux 8 or 9, AlmaLinux OS 8 or 9, Oracle Linux 8 or 9, or RHEL 8 or 9.**

Upgrades paths out of CentOS 6, CentOS 7, CentOS 8, CentOS Stream 8, RHEL 7, and Oracle Linux 7, are presented in this flow chart:

![OS upgrades diagram](https://github.com/user-attachments/assets/1ba79008-289a-4756-a1ad-23ef54112b8f)

We provide guidance for the seven tools represented above:

*   [Alma ELevate](#alma-elevate) (orange arrows)

*   [Leapp for Oracle](#leapp-for-oracle) (yellow arrows)

*   [Leapp for RHEL](#leapp-for-rhel) (blue arrows)

*   [migrate2rocky](#migrate2rocky) (purple arrow)

*   [almalinux-deploy](#almalinux-deploy) (magenta arrow)

*   [centos2ol](#centos2ol) (gray arrow)

*   [convert2RHEL](#convert2rhel) (black arrow)

# Alma ELevate

Alma ELevate is a tool that can be used to upgrade:

*   **From CentOS 6 to CentOS 7**,

*   **From CentOS 7 to Rocky Linux 8** and **from Rocky Linux 8 to Rocky Linux 9**,

*   **From CentOS 7 to AlmaLinux OS 8** and **from AlmaLinux OS 8 to AlmaLinux OS 9**,

*   **From CentOS 7 to Oracle Linux OS 8**,

and additionally:

*   **From CentOS 7 to EuroLinux 8** and **from EuroLinux 8 to EuroLinux 9**.

Alma ELevate can also be used to upgrade from CentOS 7 to CentOS Stream 8, and then another process can be used to upgrade from CentOS Stream 8 to CentOS Stream 9, but this is not recommended. If you use Alma ELevate to upgrade from CentOS 7 to Oracle Linux OS 8, you will then need to use [Leapp for Oracle](#leapp-for-oracle) to upgrade from Oracle Linux 8 to Oracle Linux 9.

The LOCKSS Community Wiki page [Alma ELevate](Alma-ELevate) provides guidance for how to use this tool, and the LOCKSS support team stands ready to assist you with it.

# Leapp for Oracle

Leapp for Oracle is a tool that can be used to upgrade **from Oracle Linux 7 to Oracle Linux 8** and **from Oracle Linux 8 to Oracle Linux 9**.

Resources:

*   [Upgrading Systems With Leapp](https://docs.oracle.com/en/operating-systems/oracle-linux/8/leapp) in the [Oracle Linux 8 Documentation](https://docs.oracle.com/en/operating-systems/oracle-linux/8/index.html), documenting the upgrade from Oracle Linux 7 to Oracle Linux 8.
*   [Oracle Linux Upgrades with Leapp](https://www.youtube.com/watch?v=kxeBILa3YNc) on the [Oracle Learning](https://www.youtube.com/@OracleLearning) channel on [Youtube](https://www.youtube.com/), demonstrating the upgrade from Oracle Linux 7 to Oracle Linux 8.
*   [Simplifying In-Place Upgrade from Oracle Linux 7 to 8 with Leapp](https://blogs.oracle.com/linux/post/simplifying-in-place-upgrade-from-oracle-linux-7-to-8-with-leapp) on the [Oracle Blogs](https://blogs.oracle.com/), a blog post discussing the upgrade from Oracle Linux 7 to Oracle Linux 8.
*   [Upgrading System With Leapp](https://docs.oracle.com/en/operating-systems/oracle-linux/9/leapp/) in the [Oracle Linux 9 Documentation](https://docs.oracle.com/en/operating-systems/oracle-linux/9/index.html), documenting the upgrade from Oracle Linux 8 to Oracle Linux 9.
*   [Upgrade Oracle Linux 8 to Oracle Linux 9 using Leapp](https://blogs.oracle.com/linux/post/upgrade-oracle-linux-8-to-oracle-linux-9-using-leapp) on the [Oracle Blogs](https://blogs.oracle.com/), a blog post discussing the upgrade from Oracle Linux 8 to Oracle Linux 9.

_The LOCKSS Support team is ready to assist you with these upgrade procedures._

# Leapp for RHEL

Leapp for RHEL is a tool that can be used to upgrade:

*   **From RHEL 7 to RHEL 8**,

*   **From RHEL 8 to RHEL 9**.

Resources:

*   [Upgrading from RHEL 7 to RHEL 8](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/upgrading_from_rhel_7_to_rhel_8/index) in the [RHEL 8 Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/), documenting the upgrade from RHEL 7 to RHEL 8.
*   [Upgrading from RHEL 8 to RHEL 9](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/upgrading_from_rhel_8_to_rhel_9/index) in the [RHEL 9 Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/), documenting the upgrade from RHEL 8 to RHEL 9.

_The LOCKSS Support team is ready to assist you with these upgrade procedures._

# migrate2rocky

`migrate2rocky` is a tool that can be used to upgrade:

*   **From CentOS 8 to Rocky Linux 8**,

*   **From CentOS Stream 8 to Rocky Linux 8**,

and additionally:

*   **From AlmaLinux OS 8 to Rocky Linux 8**,

*   **From Oracle Linux 8 to Rocky Linux 8**,

*   **From RHEL 8 to Rocky Linux 8**.

You will then need to use [Alma ELevate](#alma-elevate) to upgrade from Rocky Linux 8 to Rocky Linux 9.

Additionally, `migrate2rocky9` is a tool that can be used to upgrade:

*   **From CentOS Stream 9 to Rocky Linux 9**,

*   **From AlmaLinux OS 9 to Rocky Linux 9**,

*   **From Oracle Linux 9 to Rocky Linux 9**,

*   **From RHEL 9 to Rocky Linux 9**.

Resources:

*   [How to migrate to Rocky Linux from CentOS Stream, CentOS, AlmaLinux, RHEL, or Oracle Linux](https://docs.rockylinux.org/guides/migrate2rocky/) in the [Rocky Linux Documentation](https://docs.rockylinux.org/), documenting these upgrade paths.

_The LOCKSS Support team is ready to assist you with these upgrade procedures._

# almalinux-deploy

``almalinux-deploy`` is a tool that can be used to upgrade:

*  **From CentOS 8 to AlmaLinux OS 8**,

*  **From CentOS Stream 8 to AlmaLinux OS 8** and **from CentOS Stream 9 to AlmaLinux OS 9**,

and additionally:

*  **From Rocky Linux 8 to AlmaLinux OS 8** and **from Rocky Linux 9 to AlmaLinux OS 9**,

*  **From Oracle Linux 8 to AlmaLinux OS 8** and **from Oracle Linux 9 to AlmaLinux OS 9**,

*  **From RHEL 8 to AlmaLinux OS 8** and **from RHEL 9 to AlmaLinux OS 9**.

If you upgrade to AlmaLinux OS 8, you will then need to use [Alma ELevate](#alma-elevate) to upgrade from AlmaLinux OS 8 to AlmaLinux OS 9.

Resources:

*   [AlmaLinux Migration Guide](https://wiki.almalinux.org/documentation/migration-guide.html) in the [AlmaLinux Wiki](https://wiki.almalinux.org/), documenting these upgrade paths.

_The LOCKSS Support team is ready to assist you with these upgrade procedures._

# centos2ol

``centos2ol`` is a tool that can be used to move **from CentOS or Rocky to the equivalent Oracle Linux**. If you move from a distro that is less than 9, you will then need to use [Leapp for Oracle](#leapp-for-oracle) to upgrade from that Oracle Linux to 7, or 8, or 9.

centos2ol.sh can be used to convert:

*  **From CentOS 6 to Oracle Linux 6**,

*  **From CentOS 7 to Oracle Linux 7**,

*  **From CentOS 8 to Oracle Linux 8**

and additionally:

*  **From Rocky Linux 8 to Oracle Linux 8**,
 
*  **From Rocky Linux 9 to Oracle Linux 9**

Resources:

*   [Switch to Oracle Linux](https://docs.oracle.com/en/solutions/migrate-centos-ora-linux/switch-oracle-linux1.html#GUID-DDCDDD86-BF2F-43CF-AB95-6D7CB626763C) will prepare you to run the [centos2ol.sh script](https://github.com/oracle/centos2ol)

_The LOCKSS Support team is ready to assist you with these upgrade procedures._

# convert2RHEL

``convert2RHEL`` is a conversion tool that can be used to convert **from CentOS, Alma, Oracle, or Rocky to RHEL**. If you convert from a version less than 9, you will need to use [Leapp for RHEL](#leapp-for-rhel) to upgrade to the desired RHEL version.

convert2RHEL can be used to convert:

*  **From CentOS 7 to RHEL 7**,

*  **From CentOS 8 to RHEL 8**,

*  **From Oracle Linux 7 to RHEL 7**,

*  **From Oracle Linux 8 to RHEL 8**,

*  **From Alma Linux to RHEL 8**,

*  **From Rocky 8 to RHEL 8**

and additionally (see [unsupported conversions](https://access.redhat.com/articles/2360841) for information on the next two):

*  **From Scientific Linux 7 to RHEL 7**,
 
*  **From CentOS Stream 8 to RHEL 8**

Resources:

*   [Converting from a Linux distribution to RHEL using the Convert2RHEL utility](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html-single/converting_from_a_linux_distribution_to_rhel_using_the_convert2rhel_utility/index#idm139634282451696)

*   [Guidance on conversions from CentOS 6 and Oracle Linux 6](https://access.redhat.com/articles/2360841)

_The LOCKSS Support team is ready to assist you with these upgrade procedures._