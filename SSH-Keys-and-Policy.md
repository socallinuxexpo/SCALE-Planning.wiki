SCALE is moving towards Post-Quantum resistant cryptography in order to protect our users, our data, and our infrastructure.

This page aims to walk you through creating SSH keys that will work with our infrastructure.

There are two kinds of keys we support: `mldsa44-ed25519` and 4k `rsa`. `mldsa44-ed25519` is post-quantum resistant, but not everything supports it yet. 4k `rsa` keys are the classical option we are supporting as a transition path.

As of today, our servers don't yet accept `mldsa44-ed25519` (we're waiting on [some backports](https://gitlab.com/redhat/centos-stream/rpms/openssh/-/merge_requests/237)), but they will soon. So you *must* generate _both_ types (if your local SSH doesn't support mldsa keys yet, do 4k `rsa` now, and `mldsa44-ed25519` once you can upgrade).

# Generating keys

If you don't have compliant keys, you'll need to make one of each. Here are the basic commands, but **before running them, see the additional options you may want to add below**.

**NOTE**: `mldsa44-ed25519` keys require OpenSSH 10.6 or later. Determine your version with `ssh -V`.

```shell
# Generate the PQ resistant key
ssh-keygen -t mldsa44-ed25519 -a 100
# Generate the 4k RSA key
# NOTE!! This will overwrite existing RSA keys unless you use `-f` to specify a different path!
ssh-keygen -t rsa -b 4096 -a 100
```

Each will ask you to set a passphrase, **PLEASE SET A STRONG PASSPHRASE**.

Other options to consider:

* `-C <some comments>` - Set a comment for your key like "phil's scale key".
* `-f <some path>` - by default this will be written to `~/.ssh/id_<keytype>` (and `~/.ssh/id_<keytype>.pub`). If you want another path, use this flag. Using a non-default path will mean `ssh` does not try these keys automatically unless you add them to your `~/.ssh/config` with an `IdentityFile <path>` line (you can repeat this directive).
* A note on `-a` - the `-a 100` is not strictly necessary, but we highly recommend it. It will make it harder for someone to brute-force your passphrase if they ever gain access to your private key. However, it does make it take slightly longer (about 1 second) to decrypt your private key when you type in your passphrase.

# Adding keys to Chef

You will create a new json file (or update an existing one) in [fb_ssh_authorized_keys](https://github.com/socallinuxexpo/scale-chef/tree/main/data_bags/fb_ssh_authorized_keys). There is one file per user. You must already have been provisioned an account for this to have any effect.

Take the **PUBLIC KEY CONTENTS** from the .pub file (`~/.ssh/<name>.pub`) and add it to the appropriate JSON file. **NEVER** share the contents of the file without `.pub` in the name.

The JSON-key for each SSH key must be in the format "<username> <keytype> <size>" where "size" is keysize for classical keys (e.g. 4096) or matrix size for ML keys (e.g. 44). Note that for mldsa44 keys, ssh-keygen will claim it's 512, it's not, it's always 44.

If you have more than one key of the same type and size you may add an additional descriptor of your choosing afterward such as "#2" or "work key" or whatever.

The "id" must match the filename/username, e.g. `"id": "phil"`.

See [this example](https://github.com/socallinuxexpo/scale-chef/blob/main/data_bags/fb_ssh_authorized_keys/phil.json) for a well-formed file.

Make a pull-request and feel free to ping us in #infra on slack to get it reviewed.