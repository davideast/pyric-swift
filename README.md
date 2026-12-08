# Pyric Swift Client (SwiftPM Mirror)

This repository is an automated, read-only Swift Package Manager distribution mirror of `packages/swift-client` from [davideast/pyric](https://github.com/davideast/pyric).

Do not open issues or pull requests here. Report bugs, request features, and submit changes in [https://github.com/davideast/pyric](https://github.com/davideast/pyric).

## Installation

### Swift Package Manager (`Package.swift`)

```swift
dependencies: [
    .package(url: "https://github.com/davideast/pyric-swift.git", from: "0.1.0-alpha.40"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "PyricFirestore", package: "pyric-swift"),
        ]
    ),
]
```

### Xcode

1. Open **File -> Add Package Dependencies...**
2. Enter `https://github.com/davideast/pyric-swift.git`.
3. Select the version rule (for example **Exact Version** `0.1.0-alpha.40` or **Up to Next Minor Version**) and add the library products your target needs.

## Available Library Products

- `PyricFirestore`
- `FirebaseAuth`
- `PyricDatabase`
- `PyricAppCheck`
- `PyricStorage`
- `PyricAI`
- `PyricFunctions`
- `PyricMessaging`
- `PyricCrashlytics`
- `PyricDebugUI`
- `FirebaseCore`
- `FirebaseFirestore`
- `FirebaseDatabase`
- `FirebaseAppCheck`
- `FirebaseStorage`
- `FirebaseAI`
- `FirebaseFunctions`
- `FirebaseMessaging`
- `FirebaseCrashlytics`

## Mirror Provenance

- Source repository: [https://github.com/davideast/pyric](https://github.com/davideast/pyric)
- Source path: `packages/swift-client`
- Source ref: `v0.1.0-alpha.40`
- Source commit: [`e793cfcc69c1`](https://github.com/davideast/pyric/commit/e793cfcc69c10b578750c7f87d9627359e7060b5) (`e793cfcc69c10b578750c7f87d9627359e7060b5`)

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE).
