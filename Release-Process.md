* Test the jar against `Anki-Android`
* Pull the latest version of `main`
* Update `gradle.properties`: increment version number 
* Obtain changelog: compare from [last tag](https://github.com/david-allison-1/Anki-Android-Backend/tags)
* Commit the change to `gradle.properties`
   * Title: `release: x.x.x`
   * body: changelog
* Pull Request and merge into main \[[sample](https://github.com/david-allison-1/Anki-Android-Backend/commit/281566d9017516df838e4fae5db2304ff38a866b)\]
* Add and push tag (`x.x.x`)
* Pre-publish to OSS Sonatype
  * Run https://github.com/david-allison-1/Anki-Android-Backend/actions/workflows/publish_library.yml
  * Run https://github.com/david-allison-1/Anki-Android-Backend/actions/workflows/publish_testing.yml
  * If either fails, resolve the issue and start again with a new version number
* Login to [OSS Sonatype](https://oss.sonatype.org/#stagingRepositories) 
    * [Staging Repositories](https://oss.sonatype.org/#stagingRepositories)
* Close both repositories
* Release both repositories
    * Automatically Drop
* Update `Anki-Android`'s dependency