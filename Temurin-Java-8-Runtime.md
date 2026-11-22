**Summary:** This document describes replacing OpenJDK java 8 runtime with Temurin java 8 runtime on RHEL8 and RHEL9 linux variants.

### The Preupgrade process

1. Install Temurin Yum Repo

```
sudo cat <<EOF > /etc/yum.repos.d/adoptium.repo
[Adoptium]
name=Adoptium
baseurl=https://packages.adoptium.net/artifactory/rpm/rhel/\$releasever/\$basearch
enabled=1
gpgcheck=1
gpgkey=https://packages.adoptium.net/artifactory/api/gpg/key/public
EOF
```
