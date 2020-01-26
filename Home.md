Release process 
***
- edit release note
- tag source code with tag : "X.Y.Z"
- merge into master
- generate artifacts with release version "X.Y.Z"
- upload them to oss.sonatype.org staging repository. Promote artifacts as release.
- upload them to download.eclipse.com
- upload them to github release