That's a todolist for releases.

* update wiki Roadmap
* write release note
* write blog article
* re-run Cobalt-Web-Sources script to update Cobalt-Web-Android and Cobalt-Web-iOS
* check that Cobalt, Cobalt-Web-Android and Cobalt-Web-iOS submodules are up to date with the latest commits of the branch
* create a zip from an submodule-inited version of Cobalt repository
* join this zip to the release notes
* Close related bugs on github
* merge wiki branch into master
* Update all Cobalt repositories to the new branch :
  * Cobalt, 
  * Cobalt-iOS, 
  * Cobalt-Android, 
  * Cobalt-Web-Android, 
  * Cobalt-Web-iOS, 
  * Cobalt-Web-Sources to the new branch
* Update samples repositories to the new branch
* Update plugins repositories to the new branch
* If any change to the CLI, `npm publish` them.
* publish the release
* update link to the zip in index.php on the website
* publish the blog article
* tweet and share on linkeding the blog article
* Pull latest Catalog Android and Catalog iOS
  * Publish new iOS version (changing product name to "Cobalt Catalog" in build phases)
  * Publish new Android version
* say thank you on Slack
* Email everyone you know if big update