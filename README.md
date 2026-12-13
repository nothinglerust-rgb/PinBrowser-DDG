# PinBrowser (DuckDuckGo iOS fork)

PinBrowser is an independent iOS browser fork based on DuckDuckGo's open-source Apple browser code. It retains the upstream WebKit browser, privacy protections, content blocking, bookmarks, favorites, and browser customization while disabling DuckDuckGo AI and hiding subscription, purchase, and paid-feature entry points from normal browser UI. PinBrowser-specific privacy and interface changes are maintained on this fork.

## Building

### Submodules

We use submodules, so you will need to bring them into the project in order to build and run it:

Run `git submodule update --init --recursive`

### External iOS fork builds

The private Duck Sans font package is not included in this fork; the app uses system font fallbacks. The Xcode project and Swift package lockfile have both been updated to avoid resolving that private dependency.

For local development, copy `iOS/Configuration/ExternalDeveloper.example.xcconfig` to `iOS/Configuration/ExternalDeveloper.xcconfig` and set a unique bundle identifier and app-group prefix. The local file is gitignored. Set `DEVELOPMENT_TEAM` in your build environment only when signing with your own Apple Developer account. Unsigned builds should disable code signing in the build configuration.

A Codemagic workflow named `pinbrowser-ios-unsigned` is included in `codemagic.yaml`. It resolves packages, archives the `iOS Browser` scheme without signing, and packages `PinBrowser.ipa`. The resulting IPA is unsigned and must be re-signed before installation on a standard iPhone. The workflow has not yet been run against Codemagic.

### macOS developer details

If you're not part of the DuckDuckGo team, go to Signing & Capabilities to select your team and custom bundle identifier.

### Dependencies

We use Swift Package Manager for dependency management, which shouldn't require any additional set up.

### SwiftLint

We use [SwifLint](https://github.com/realm/SwiftLint) for enforcing Swift style and conventions, so you'll need to [install it](https://github.com/realm/SwiftLint#installation).

## Terminology

We have taken steps to update our terminology and remove words with problematic racial connotations, most notably the change to `main` branches, `allow lists`, and `blocklists`.

## Contribute

Please refer to the [contributing](CONTRIBUTING.md) doc.

## Discuss

Contact us at https://duckduckgo.com/feedback if you have feedback, questions or want to chat. You can also use the feedback forms embedded within our mobile & desktop apps - to do so please navigate to the app's settings menu and select "Send Feedback".

## License

DuckDuckGo is distributed under the Apache 2.0 [license](https://github.com/duckduckgo/apple-browsers/blob/master/LICENSE.md).

Copyright 2026 DuckDuckGo

Duck Sans is a proprietary typeface created by Fontwerk and licensed to DuckDuckGo under commercial terms. Duck Sans font files are not licensed under the Apache License, Version 2.0, or covered by any open-source license applicable to this repository. You may not extract, copy, distribute, modify, or use Duck Sans font files for any purpose outside of running this software as distributed by DuckDuckGo. Redistributions of compiled builds that include Duck Sans must retain this notice. All rights in and to Duck Sans are reserved by Fontwerk (fontwerk.com).

If you do not have a valid Duck Sans license, remove the DuckSansFont package and the app will fall back to the system font at runtime.
