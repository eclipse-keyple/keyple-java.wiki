# Release process 

Artifacts : keyple-java-core, keyple-java-calypso, keyple-java-plugin-stub, keyple-java-plugin-pcsc, keyple-java-plugin-remotese
* edit release note
* merge a release PR:
** make keyple-java-example point to version "X.Y.Z"
** change readme.md 
* tag source code with tag : "X.Y.Z"
* merge into master
* generate artifacts with release version "X.Y.Z"
* upload them to oss.sonatype.org staging repository. Promote artifacts as release.
* upload them to download.eclipse.com
* upload them to github release