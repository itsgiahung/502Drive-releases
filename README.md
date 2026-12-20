# 502Drive releases

Release files for 502Drive: archives, Linux packages, the Windows installer and the
install scripts. The source code is not published here.

Install:

```sh
# Linux / macOS
curl -fsSL https://github.com/itsgiahung/502Drive-releases/releases/latest/download/install.sh | sh
```

```powershell
# Windows
irm https://github.com/itsgiahung/502Drive-releases/releases/latest/download/install.ps1 | iex
```

Updating: `502drive update --install --restart` (or `/update` in the app).

Every release has `checksums.txt` (SHA-256 of each file) and `checksums.txt.sig`, an
ed25519 signature checked by the app against this key:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAvPHeKY+WIKeUBkYkarZYUFH2milX5dUYtMXHkPewzDQ=
-----END PUBLIC KEY-----
```
