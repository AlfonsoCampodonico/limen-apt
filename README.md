# Limen's apt repository

Limen 0.9.23 for Debian 12+ and Ubuntu 22.04+, on amd64 and arm64. Generated
by `dev/release/apt.sh` in [limen-lang](https://github.com/AlfonsoCampodonico/limen-lang):
every push replaces this repository, so don't change it by hand.

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://alfonsocampodonico.github.io/limen-apt/limen.gpg | sudo tee /etc/apt/keyrings/limen.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/limen.gpg] https://alfonsocampodonico.github.io/limen-apt stable main" | sudo tee /etc/apt/sources.list.d/limen.list
sudo apt update && sudo apt install limen
```


Tools written in Limen are here too, to `apt install` by name: limq.

Then `sudo apt upgrade` brings each new release. The indexes are signed
with the key in `limen.gpg` (also `limen.asc`), fingerprint `155432851001DBACB2AE2B7BF6AF869343361AF5`.
