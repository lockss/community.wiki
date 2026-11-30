**Summary:** This document describes replacing OpenJDK java 8 runtime with Temurin java 8 runtime on LOCKSS 1.0 servers running RHEL8 and RHEL9 linux variants.

### OpenJDK Replacement Process

1. Check Java version

```
java -version
```

<details>
  <summary>Click to view sample output from "java -version" showing active OpenJDK 8 java</summary>

```
openjdk version "1.8.0_514"
OpenJDK Runtime Environment (build 1.8.0_514-b01)
OpenJDK 64-Bit Server VM (build 25.514-b01, mixed mode)
```

</details>
<br>
<br>

2. Install Temurin Repository GPG Key

```
sudo curl -fsSL https://packages.adoptium.net/artifactory/api/gpg/key/public -o /etc/pki/rpm-gpg/RPM-GPG-KEY-adoptium
```
<br>
<br>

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
<br>
<br>

4. Stop LOCKSS

```
sudo systemctl stop lockss
```
<br>
<br>

5. Install Temurin Java 8 runtime

```
sudo dnf install temurin-8-jre-headless
```
<br>
<br>

6. Switch Java Configuration

```
sudo alternatives --config java
```
This command will show at least two java 8 distributions, change the active distribution to Temurin by entering the selection number (probably  "2") next to the Temurin distribution.

<details>
  <summary>Click to view sample output from "alternatives --config java" </summary>

```
There are 2 programs which provide 'java'.

  Selection    Command
-----------------------------------------------
 + 1           java-1.8.0-openjdk.aarch64 (/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.514.b01-1.2.el9.aarch64/jre/bin/java)
*  2           /usr/lib/jvm/java-8-temurin-jre-headless/bin/java

Enter to keep the current selection[+], or type selection number: 2
```
</details>
<br>
<br>

7. Check Java Version again

```
java -version
```
<details>
  <summary>Click to view sample output from "java -version" showing active Temurin 8 java</summary>

```
openjdk version "1.8.0_514"
OpenJDK Runtime Environment (Temurin)(build 1.8.0_514-b01)
OpenJDK 64-Bit Server VM (Temurin)(build 25.514-b01, mixed mode)
```
</details>
<br>
<br>

8. Start LOCKSS

```
sudo systemctl start lockss
```
<br>
<br>

### OpenJDK Removal Process (optional)

Removing OpenJDK Java 8 runtime is not required.  The removal process will potentially uninstall a large number of dependencies and possibly break the /usr/bin/java link.

1. Remove OpenJDK Java 8 runtime

```
sudo dnf remove java-1.8.0-openjdk java-1.8.0-openjdk-headless
```
<br>
<br>

2. Test Java

```
java -version
```

If the result is "java: command not found" then the /usr/bin/java link is missing.  Repair the missing link by running this again:

```
sudo alternatives --config java
```
This command will show the Temurin java 8 distribution as selection 1, just hit enter.  This will create the missing /usr/bin/java link.

<details>
  <summary>Click to view sample output from "alternatives --config java" </summary>

```
There is 1 program that provides 'java'.

  Selection    Command
-----------------------------------------------
*+ 1           /usr/lib/jvm/java-8-temurin-jre-headless/bin/java

Enter to keep the current selection[+], or type selection number:
```
</details>