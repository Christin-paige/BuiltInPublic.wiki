# 🔐 Setting up SSH Commit Signing for Verified Commits

We require **signed commits** in this repository. This ensures all commits are **authentic** and show up as **Verified ✅** in GitHub.

Follow these steps to configure SSH commit signing:

---

## 1. Generate (or Reuse) an SSH Key

If you don’t already have one:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
*Use the same email that is used with your GitHub account.*

- Accept the default location (~/.ssh/id_ed25519)

- Optionally set a passphrase (*Recommended*)

This creates:

`~/.ssh/id_ed25519` (private key - keep safe, do not share)

`~/.ssh/id_ed25519.pub` (public key - can be shared)

2. Add the `Public Key` to GitHub

Copy your public key:
```bash
cat ~/.ssh/id_ed25519.pub
```


Go to GitHub → Settings → SSH and GPG keys → New SSH key

Choose Key type: `Signing Key`

Paste the key and save

## 3. Configure Git to Use SSH Signing

Run these commands:
```bash
git config --global gpg.format ssh
```
```bash
git config --global user.signingkey ~/.ssh/id_ed25519.pub
```
```bash
git config --global commit.gpgsign true
```
```bash
git config --global tag.gpgsign true
```

This tells Git to:

- Use SSH for signing

- Sign commits and tags by default

- Use your SSH key as the signing key

## 4. Make a Signed Commit
```bash
echo "test" >> signed.txt
```
```bash
git add signed.txt
```
```bash
git commit -m "chore: test signed commit"
```
```bash
git push
```

## 5. Verify in GitHub

- Open the commit on GitHub

- You should see a `Verified ✅` badge

- Expanding the badge should say “Signed with SSH”

## Troubleshooting

### Commit shows as `Unverified`?

Make sure you added your key as a `*Signing Key*`, not just an `*Authentication Key*`

Run:

```bash
git config user.email
```
```bash
git config user.name
```

Also after a commit you can verify the `*Signing Key*` looks correct by running this command

Run:

```bash
git log --show-signature -1

Good "git" signature for <email> with ED25519 key <Key value here>
Author: Your Name <you@me.com>
Date:   Tue Sep 30 09:47:27 2025 -0400

```

**Ensure they match your GitHub account**

Repo overrides global config?
Run inside the repo:
```bash
git config --unset gpg.format
```
```bash
git config --unset gpg.x509.program
```



to clear old Sigstore/GPG settings.

# That’s it! From now on, all your commits and tags will be SSH-signed and show as `Verified` in GitHub.