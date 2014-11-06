# Before release
* Open bugzilla and check that there is 0 open release blocker bugs
* Verify if there is no information about current issues found by testers
* Make sure there is no new bug that was introduced since last release, preferably run huggle yourself for few hours so that you can be sure it works

# Release
* git tag -a <version> (git tag -a 3.1.2)
* git push origin <version>
* Create a release on github by editing the tag
* Build version for windows, linux and Mac, upload the packages, except for linux on github

# After-party
* Increment Template:Huggle/Version
* Update download links on meta:Huggle/Download
* Update changelog links
* Increment last version on updater, but only once all uploads work
* Update #huggle
* Have some vodka!