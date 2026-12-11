# Pyric Swift Client (SwiftPM Mirror)

This repository is an automated, read-only Swift Package Manager distribution mirror of `packages/swift-client` from [davideast/pyric](https://github.com/davideast/pyric).

Do not open issues or pull requests here. Report bugs, request features, and submit changes in [https://github.com/davideast/pyric](https://github.com/davideast/pyric).

## Installation

### Swift Package Manager (`Package.swift`)

```swift
dependencies: [
    .package(url: "https://github.com/davideast/pyric-swift.git", from: "0.1.0-alpha.42"),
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
3. Select the version rule (for example **Exact Version** `0.1.0-alpha.42` or **Up to Next Minor Version**) and add the library products your target needs.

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
- Source ref: `v0.1.0-alpha.42`
- Source commit: [`44b56a6446d0`](https://github.com/davideast/pyric/commit/44b56a6446d0b146aeb9d78235b53efbe6c008ed) (`44b56a6446d0b146aeb9d78235b53efbe6c008ed`)

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE).
