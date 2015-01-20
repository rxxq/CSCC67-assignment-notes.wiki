# Welcome to our CSCC69 group wiki!

You can find pages for each assignment/task in the sidebar on the right.

### Connecting to our source code repo (group members only)

1. On each computer that you intend to do work on, cd into your `~/.ssh` directory (create it if it doesn't exist).
2. Then create a file named `config` (or append to it if it already exists). Add the following text:
```
host bestway
    user bestway
    hostname the-bestway.com
    identityfile ~/.ssh/id_rsa
    port 2222
```
3. 