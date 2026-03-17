# DontDeleteMyAccount

Back when I cared to maintain a Google developer account, they
constantly had it out for me and would repeatedly try to close my
account for various reasons. One was claiming I hadn't published
enough Android app updates through it recently. Hence this app, whose
sole purpose was to be an app that could be published so the account
could be kept open.

Obviously if you wanted to use this yourself, you would have to go in
and change the bundle identifier. And possibly other things; really
there is no accounting for the Kafkaesque brutality of Google, maybe
they will hit you with the ban hammer because they claim you're doing
a fraud by being too similar to this app that was already on my
account. They're come at me for way stupider reasons than that.

But this may serve as a useful template nevertheless.

## Usage

You'll need to init a keystore, something like:

```
keytool -genkey -v -keystore app/keystore.jks -storepass "somecoolpassword" -alias key0 -keyalg RSA -keysize 4096 -validity 100000 -deststoretype pkcs12
```

Then you need to build the app, something like:

```
KS_PASSWORD="somecoolpassword" ./gradlew :app:bundleRelease
```

It should pick up the signing key from the keystore automatically. And
generate a signed APK somewhere that you can upload to the godforsaken
wasteland of the Google Play Developer Console(tm).
