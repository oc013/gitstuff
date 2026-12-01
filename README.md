# Secondary git identities with GPG

Concise notes and helper script to setup secondary git/github identities. Focused on Ubuntu 20+

Setup SSH Key
--------
Generate a new SSH key
```
ssh-keygen -t ed25519 -f ~/.ssh/secondaryid
```

Output and save the pubkey to github etc:
```
cat ~/.ssh/secondaryid.pub
```

Make git use this key with `core.sshCommand`. Set it on a single repo:
```
git config core.sshCommand "ssh -o IdentitiesOnly=yes -i ~/.ssh/secondaryid"
```
Or add it to the `.gitconfig` a directory `includeIf`s (see below) so every repo in that directory picks it up. No `~/.ssh/config` alias needed.

`IdentitiesOnly=yes` stops ssh from offering other keys to the remote.

Clone repos with the normal URL
```
git clone git@github.com:oc013/gitstuff.git
```

Generate GPG key
--------
List existing GPG key you might want to use:
```
gpg --list-secret-keys --keyid-format=long
```

Generate a key with default encryption,  >= 4096 bits and no expiration:
```
gpg --full-generate-key
```

From the list of keys extract the key id from the line starting with `sec` in this example the key id will be `3AA5C34371567BD2`
```
sec   rsa4096/3AA5C34371567BD2 2022-06-23 [SC]
```

Export the pubkey to import into github etc
```
gpg --armor --export 3AA5C34371567BD2
```

Use the Script
--------
Setup the config file by copying and editing it with the user info and ssh key for the identity you want to apply:
```
cd ~/repos/gitstuff
cp config.example config
```

The script also applies `core.sshCommand` for `sshkey` so git pushes with that identity's key.

Then from the repo you want to configure and add GPG signing to:
```
cd ~/repos/repotoconfigure
~/repos/gitstuff/gitstuff.sh
```

Apply Identity to a Directory and All its Sub-Directories
--------
Instead of applying the override to each individual repo you checked out, you can use `includeIf` in the global `~/.gitconfig` to dynamically include another .gitconfig with pattern matching.

The second .gitconfig you include will override the variables defined in the global config.

Example `~/.gitconfig`:
```
[user]
        name = oc013
        email = 101832295+oc013@users.noreply.github.com
        signingkey = 3AA5C34371567BD2

[commit]
        gpgsign = true

[includeIf "gitdir:~/repos/0secondaryid/"]
    path = ~/repos/0secondaryid/.gitconfig
```

Example `~/repos/0secondaryid/.gitconfig`:
```
[user]
        name = secondaryid
        email = 123456789+secondaryid@users.noreply.github.com
        signingkey = ABCDEFGHIJKLMNOP
[commit]
        gpgsign = true
[core]
        sshCommand = ssh -o IdentitiesOnly=yes -i ~/.ssh/secondaryid
```
In this example any commits made from repos inside the directory `~/repos/0secondaryid/` will use the second identity and key, effectively creating a workspace for that identity with less configuration required as you add new repos to it.

See also
--------

https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#gpg-commit-signature-verification

https://git-scm.com/docs/git-config#_includes