<p align="center"><img src="docs/icon.png" width="128" alt="Network Orbit icon: an anatomical heart"></p>

# Network Orbit

Your UniFi network as a living thing, in a native macOS window written entirely in
[Blood](https://blood-lang.org).

![Veins: the gateway is a beating heart, devices hang on veins](docs/veins.png)

*All screenshots show a made-up network.*

## What you see

- **Veins:** the gateway is a heart that beats faster as traffic rises. Access points and switches
  are blood cells, cables are arteries, wireless uplinks are broken arteries, and devices are drops.
- **Orbit:** the same network as planets and moons. Switch designs at the bottom left.

![Orbit: access points and switches as planets, devices as moons](docs/orbit.png)

Click anything for its details. Filter by **all**, **Wi-Fi**, **cable** or **IoT**. On large
networks, the number on a device pages through the clients that did not fit.

## What you need

- macOS on Apple silicon
- [Blood](https://github.com/anomalyco/blood) 0.0.28, and the Xcode command line tools for Clang
- A UniFi OS console (Dream Machine, Cloud Gateway, Cloud Key and the like) on your network

Self-hosted UniFi controllers are not supported.

## Build

```sh
git clone https://github.com/cbl789/network-orbit.git
cd network-orbit
blood build -o orbit
./orbit --pack          # makes dist/Network Orbit.app, icon included
```

Move `dist/Network Orbit.app` to **Applications**. To try it without a UniFi network:

```sh
./orbit --demo --veins
```

## Set up

The app opens its settings on first start. Later, click **settings** at the bottom left.

### 1. Enter the gateway address

Type the IP address or host name of your UniFi console and press **check gateway**. macOS may ask
to let the app find devices on your local network: allow it.

![Settings with an empty gateway address](docs/setup-1-address.png)

### 2. Trust its certificate

UniFi consoles sign their own certificate, so the app shows its fingerprint. This step sends no
key. Press **trust it** only on a network you know is yours.

![Settings showing a certificate fingerprint and a "trust it" button](docs/setup-2-fingerprint.png)

To compare the fingerprint yourself:

```sh
openssl s_client -connect 192.168.1.1:443 </dev/null 2>/dev/null |
  openssl x509 -pubkey -noout | openssl pkey -pubin -outform der |
  openssl dgst -sha256 -binary | openssl base64
```

### 3. Paste an API key

In UniFi, create an API key (look for **Integrations** in the Network settings), copy it, and press
**paste key**. It goes from the clipboard to your macOS Keychain and is never shown. Copy something
else afterwards to clear the clipboard.

![Settings with a trusted fingerprint, ready for the key](docs/setup-3-key.png)

> A UniFi API key has the rights of the admin who created it. Create it from a **view-only** admin
> if you can. The app only ever sends `GET` requests.

### 4. Pick the site and your IoT devices

**next site** steps through your UniFi sites. For IoT, enter part of a network or Wi-Fi name, or an
address prefix such as `192.168.20.`. Left empty, names containing `iot` count.

![Settings once the key is saved](docs/setup-4-done.png)

The app refreshes about every 16 seconds.

## How it treats your data

- The key is stored in the login Keychain and read once each time the app starts. After rebuilding
  the app, macOS asks once whether it may read it: choose **Always Allow**, or paste the key again.
- The app compares the gateway's public key with the one you trusted **before** it sends anything.
  A new gateway or certificate needs a new **check** and **trust**, and the key again.
- It talks to your gateway only. The last snapshot (device names and addresses) is cached in
  `~/Library/Application Support/Network Orbit`.
- Nothing here has had a security audit, and Blood itself is pre-alpha.

## Code

| File | What is in it |
|---|---|
| `main.blood` | window, state, input, the orbit design |
| `veins.blood` | the heart, arteries and veins |
| `layout.blood` | placing any number of devices |
| `settings.blood` | the settings screen |
| `helper.blood` | the background jobs: check, trust, save key, fetch |
| `gateway.blood` | pinned TLS and other macOS calls |
| `store.blood` | preferences, Keychain, clipboard |
| `convert.blood` | UniFi's answers to the app's snapshot |
| `pack.blood` | the app icon and `.app` bundle |
| `demo.blood` | the made-up network |

All of it is Blood. It calls macOS frameworks (CoreFoundation, CFNetwork, Security) for TLS, the
Keychain and preferences, and Apple's `codesign` when packaging.

```sh
blood check && blood test
```

Not affiliated with Ubiquiti or the Blood project.

## License

[MIT](LICENSE)

**Use, build and run it at your own risk.** It comes with no warranty and no support promise, and
the authors are not liable for any damage or loss. It handles a key to your network and has had no
security audit, so read the code before you trust it.
