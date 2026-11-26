**Summary:** This document describes replacing OpenJDK java 8 runtime with Temurin java 8 runtime on LOCKSS 1.0 servers running RHEL8 and RHEL9 linux variants.

### OpenJDK Replacement Process

1. Check Java version

```
java -version
```
Sample output for OpenJDK Java 8 runtime:

> openjdk version "1.8.0_514"\
> OpenJDK Runtime Environment (build 1.8.0_514-b01)\
> OpenJDK 64-Bit Server VM (build 25.514-b01, mixed mode)


2. Install Temurin Repository GPG Key

```
sudo curl -fsSL https://packages.adoptium.net/artifactory/api/gpg/key/public -o /etc/pki/rpm-gpg/RPM-GPG-KEY-adoptium
```

3. Install Temurin Yum Repository File

```
sudo cat <<EOF > /etc/yum.repos.d/adoptium.repo
[Adoptium]
name=Adoptium
baseurl=https://packages.adoptium.net/artifactory/rpm/rhel/\$releasever/\$basearch
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-adoptium
EOF
```
4. Stop LOCKSS

```
systemctl stop lockss
```

5. Install Temurin Java 8 runtime

```
dnf install temurin-8-jre-headless
```

6. Switch Java Configuration

```
# Check that current java is OpenJDK Java 8 runtime
java -version

# Change java to Temurin Java 8 runtime
alternatives --config java

# Check that current java is Temurin Java 8 runtime
java -version
openjdk version "1.8.0_514"
OpenJDK Runtime Environment (Temurin)(build 1.8.0_514-b01)
OpenJDK 64-Bit Server VM (Temurin)(build 25.514-b01, mixed mode)
```

7. Start LOCKSS

```
systemctl start lockss
```

8. Remove OpenJDK Java 8 runtime

```
dnf remove java-1.8.0-openjdk java-1.8.0-openjdk-headless
```