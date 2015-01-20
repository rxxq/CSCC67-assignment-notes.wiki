# Welcome to our CSCC69 group wiki!

You can find pages for each assignment/task in the sidebar on the right.

### Connecting to our source code repo (group members only)

- On your computer, cd into your `~/.ssh` directory (create it if it doesn't exist).
- Then create a file named `config` (or append to it if it already exists). Add the following text:
```
host bestway
    user bestway
    hostname the-bestway.com
    identityfile ~/.ssh/id_rsa
    port 2222
```
- Generate a private/public key pair by running `ssh-keygen`. If you already have a key pair choose `n` when it asks you `Overwrite (y/n)?`
```
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/username/.ssh/id_rsa): <enter>
Enter passphrase (empty for no passphrase): <new password>
Enter same passphrase again: <new password again>
Your identification has been saved in /home/username/.ssh/id_rsa.
Your public key has been saved in /home/username/.ssh/id_rsa.pub.
The key fingerprint is:
a9:fc:07:e8:d2:20:36:22:f8:00:c2:17:ea:5c:3b:a8 sena@sita-lt.atc.tcs.com
The key's randomart image is:
    (some unimportant output deleted)
```
- Send me (Rex) your `id_rsa.pub` file (the public key of your key pair), so I can authorize you on the server.
- When I'm done, you can run `git clone bestway:CSCC69_assignments` to get the repo
- If you want to access the repo from another computer, simply copy the `config` file and `id_rsa` to the `~/.ssh` directory of the other computer.