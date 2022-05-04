## Prerequisite
* Install [EAS CLI](https://docs.expo.dev/build/setup/#1-install-the-latest-eas-cli)

## Build

### For Development (Simulator)
Run the following command in the mobile app directory.

```
eas build --profile development
```

### For Preview (Direct Install)

```
eas build --profile preview
```

## Submit to TestFlight

```
eas build -p ios --profile production
```

and then,

```
eas submit -p ios
```

## Publish at Google Play Store and App Store
Coming soon.