# Multiple GitHub Accounts Setup on Windows (Git Bash Only)

This guide explains how to use multiple GitHub accounts on the same Windows machine using SSH keys and Git Bash.

---

# Example Accounts


| Account Type     | Username       |
| ---------------- | -------------- |
| Personal         | heyshahrukh007 |
| Work / Secondary | ShahrukhFx31   |


---

# Prerequisites

Verify Git installation:

```bash
git --version
```

Verify SSH installation:

```bash
ssh -V
```

---

# Step 1: Generate SSH Keys

## Personal Account

```bash
ssh-keygen -t ed25519 -C "personal@example.com" -f ~/.ssh/github_personal
```

Files created:

```text
~/.ssh/github_personal
~/.ssh/github_personal.pub
```

---

## Work / Secondary Account

```bash
ssh-keygen -t ed25519 -C "work@example.com" -f ~/.ssh/github_work
```

Files created:

```text
~/.ssh/github_work
~/.ssh/github_work.pub
```

---

# Step 2: Add SSH Keys to GitHub

## Personal Account

Display public key:

```bash
cat ~/.ssh/github_personal.pub
```

Copy the entire output and add it to GitHub:

1. Login to your Personal GitHub account
2. Navigate to **Settings → SSH and GPG keys**
3. Click **New SSH key**
4. Title: `Windows Personal`
5. Key Type: `Authentication Key`
6. Paste the key
7. Save

---

## Work / Secondary Account

Display public key:

```bash
cat ~/.ssh/github_work.pub
```

Copy the entire output and add it to GitHub:

1. Login to your Work GitHub account
2. Navigate to **Settings → SSH and GPG keys**
3. Click **New SSH key**
4. Title: `Windows Work`
5. Key Type: `Authentication Key`
6. Paste the key
7. Save

---

# Step 3: Configure SSH

Create SSH config file:

```bash
nano ~/.ssh/config
```

Add the following configuration:

```text
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_personal

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_work
```

Save:

```text
CTRL + O
ENTER
CTRL + X
```

---

# Step 4: Test Authentication

## Personal Account

```bash
ssh -T git@github-personal
```

Expected output:

```text
Hi heyhshahrukh007! You've successfully authenticated.
```

---

## Work Account

```bash
ssh -T git@github-work
```

Expected output:

```text
Hi ShahrukhFx31! You've successfully authenticated.
```

---

# Step 5: Clone Repositories

## Personal Repository

```bash
git clone git@github-personal:rashh-sikun/mansuri-playbook.git
```

---

## Work Repository

```bash
git clone git@github-work:another-account/backend-service.git
```

---

# Step 6: Configure Git Identity Per Repository

Navigate to the repository:

```bash
cd mansuri-playbook
```

## Personal Repository

```bash
git config user.name "Shahrukh Mansuri"
git config user.email "personal@example.com"
```

Verify:

```bash
git config user.name
git config user.email
```

---

## Work Repository

```bash
git config user.name "Shahrukh Mansuri"
git config user.email "work@example.com"
```

Verify:

```bash
git config user.name
git config user.email
```

---

# Step 7: Verify Remote URL

Check repository remote:

```bash
git remote -v
```

Personal repository:

```text
origin git@github-personal:rashh-sikun/mansuri-playbook.git
```

Work repository:

```text
origin git@github-work:another-account/backend-service.git
```

---

# Step 8: Change Existing Repository Remote

If a repository was cloned using the default GitHub SSH URL:

Current:

```text
git@github.com:username/repository.git
```

Update it to use the account alias.

## Personal

```bash
git remote set-url origin git@github-personal:rashh-sikun/repository.git
```

## Work

```bash
git remote set-url origin git@github-work:another-account/repository.git
```

Verify:

```bash
git remote -v
```

---

# Optional: Automatic Git Identity by Folder

Edit global Git configuration:

```bash
nano ~/.gitconfig
```

Add:

```ini
[includeIf "gitdir:C:/Projects/Personal/"]
    path = ~/.gitconfig-personal

[includeIf "gitdir:C:/Projects/Work/"]
    path = ~/.gitconfig-work
```

---

## Personal Configuration

Create:

```bash
nano ~/.gitconfig-personal
```

Content:

```ini
[user]
    name = Shahrukh Mansuri
    email = personal@example.com
```

---

## Work Configuration

Create:

```bash
nano ~/.gitconfig-work
```

Content:

```ini
[user]
    name = Shahrukh Mansuri
    email = work@example.com
```

Now repositories inside:

```text
C:\Projects\Personal\
```

automatically use:

```text
personal@example.com
```

Repositories inside:

```text
C:\Projects\Work\
```

automatically use:

```text
work@example.com
```

---

# Troubleshooting

## Permission Denied (publickey)

Verify the correct key path exists:

```bash
ls ~/.ssh
```

Verify SSH configuration:

```bash
cat ~/.ssh/config
```

Test:

```bash
ssh -T git@github-personal
```

```bash
ssh -T git@github-work
```

---

## Wrong GitHub Account Used

Check remote URL:

```bash
git remote -v
```

Ensure the repository uses:

```text
git@github-personal:...
```

or

```text
git@github-work:...
```

instead of:

```text
git@github.com:...
```

---

## Check Current Git User

```bash
git config user.name
git config user.email
```

---

## View All Git Configuration

```bash
git config --list
```

---

# Recommended Directory Structure

```text
C:\Projects
│
├── Personal
│   ├── mansuri-playbook
│   ├── portfolio
│   └── experiments
│
└── Work
    ├── backend-service
    ├── admin-panel
    └── infrastructure
```

---

# Best Practices

- Use SSH instead of HTTPS.
- Create one SSH key per GitHub account.
- Configure Git email per repository.
- Separate work and personal repositories.
- Never share private SSH keys.
- Keep backups of SSH keys.
- Use passphrases for sensitive accounts.
- Test authentication after creating a new key.

---

# Verification Checklist

- [ ] Generated Personal SSH Key
- [ ] Generated Work SSH Key
- [ ] Added Personal Public Key to GitHub
- [ ] Added Work Public Key to GitHub
- [ ] Created SSH Config
- [ ] Tested Personal Account Authentication
- [ ] Tested Work Account Authentication
- [ ] Cloned Repositories Using Aliases
- [ ] Configured Git Username and Email
- [ ] Successfully Pushed Code From Both Accounts