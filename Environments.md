## Environment information

* **dev**: Use for development and general messing around with the database
* **QA**: Use for running automated tests
* **prod**: Use for real user data (should **never** be used for development or testing)

To access build variants, in the Android Studio menu bar, select View &rarr; Tool Windows &rarr; Build Variants.

You should use the debug variants of each flavor when testing, but you can test with release as well to make sure minify works. Prod release is currently unsigned and will not compile.

**Sometimes when switching between build variants or product flavors, Android Studio will tell you that the app installation failed when you try to compile and run. This is normal&mdash;you only need to compile and run again to overwrite the signature of the existing app and run mVax.**


## Login information

### Dev

#### Doris Brown
* **Role: Admin**
* Username: devadmin@mvax.com
* Password: devadmin1

#### Donald Brown
* **Role: Reader**
* Username: devreader@mvax.com
* Password: devreader1


### QA

#### Doris Brown
* **Role: Admin**
* Username: qaadmin@mvax.com
* Password: qaadmin1

#### Donald Brown
* **Role: Reader**
* Username: qareader@mvax.com
* Password: qareader1


### Prod

No accounts have been set up at this time.


## Key Stores

### Development Key Store
* Path: `keystores/development_key_store`
* Key Store password: &J9sclinica
* Key Alias: Development Key Store
* Key password: &J9sesperanza