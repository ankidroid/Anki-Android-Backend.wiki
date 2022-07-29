# Generate the maven artifacts that most users need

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
    * Currently David Allison and Mike Hardy have the credentials to do this
    * [Staging Repositories](https://oss.sonatype.org/#stagingRepositories)
* Close both repositories
* Release both repositories
    * Automatically Drop
* Update `Anki-Android`'s dependency

# Generate the Apple Silicon CPU architecture dylib

* Run the commands to generate it (these need testing / confirmation!)

```
davidallison@Davids-MBP rslib-bridge % pwd
/Users/davidallison/StudioProjects/Anki-Android-Backend/rslib-bridge
rustup install 1.54.0
rustup default 1.54.0
cross build --release --features no-android --verbose --target aarch64-apple
```

* Upload the dylib to the latest backend release tag and attach them as `librsdroid-arm64.dylib`