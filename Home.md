# Release process 

Artifacts : keyple-java-core, keyple-java-calypso, keyple-java-plugin-stub, keyple-java-plugin-pcsc, keyple-java-plugin-remotese, keyple-android-plugin-nfc, keyple-android-plugin-omapi 

* create and merge a branch **release_X.Y.Z** into **develop**:
* * make keyple-java-example, android examples apk point to version "X.Y.Z"
* * edit readme.md 
* * edit release note
* * set release flag to true
* * tag source code with tag : "vX.Y.Z"
* merge **develop** into **master**
* generate artifacts with release version "X.Y.Z" with jenkins pipeline
* upload them to oss.sonatype.org staging repository with jenkins pipeline. Promote artifacts as release.
* upload them to download.eclipse.com with jenkins pipeline.
* upload them to github release manually.
* create and merge a branch **init_new_version** into **develop**:
* * increment artifacts version
* * make keyple-java-example point to "+"
* * set release flag to false