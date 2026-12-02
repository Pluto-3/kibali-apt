# kibali-run package source

Signed apt source for `kibali-run`, the helper that starts an app with its settings from Kibali.

## Install (Debian, Ubuntu)

```
curl -fsSL https://pluto-3.github.io/kibali-apt/kibali-archive-keyring.gpg | sudo tee /usr/share/keyrings/kibali-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/kibali-archive-keyring.gpg] https://pluto-3.github.io/kibali-apt ./" | sudo tee /etc/apt/sources.list.d/kibali.list
sudo apt update && sudo apt install -y kibali-run
```

Check the key before trusting it:

```
gpg --show-keys /usr/share/keyrings/kibali-archive-keyring.gpg
```

Fingerprint: `099F E3F6 C825 6A55 CB41  A961 A52F D000 62F6 9E98`

## Connect a server

```
sudo kibali-run connect https://<your kibali> <code from Kibali>
sudo kibali-run --app <app> --env <env> -- <your start command>
```

## Hosting your own copy

Everything here is static files. Copy the folder to any web server or apt mirror and point
the `deb` line at it. apt checks the signature, so the copy is as trusted as this one.
