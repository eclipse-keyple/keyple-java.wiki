# Release process 

Artifacts : keyple-java-core, keyple-java-calypso, keyple-java-plugin-stub, keyple-java-plugin-pcsc, keyple-java-plugin-remotese
* create and merge a branch **release_X.Y.Z** into **develop**:
* * make keyple-java-example, android examples apk point to version "X.Y.Z"
* * edit readme.md 
* * edit release note
* * set release flag to true
* * tag source code with tag : "X.Y.Z"
* merge **develop** into **master**
* generate artifacts with release version "X.Y.Z"
* upload them to oss.sonatype.org staging repository. Promote artifacts as release.
* upload them to download.eclipse.com
* upload them to github release
* create and merge a branch **init_new_version** into **develop**:
* * increment artifacts version
* * make keyple-java-example point to "+"
* * set release flag to false