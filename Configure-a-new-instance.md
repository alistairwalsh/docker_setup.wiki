Once the instance has been created and a volume has been attached for storage, use ssh to login to the terminal of the instance and install docker, as well as modifying where docker stores images.

To make connecting with ssh more convenient, we will setup a config file with the details of the instance and a shortcut name.

On OSX
1. create a config file (no file extension) inside the .ssh directory, in your home directory, if it does not already exist.

2. Create and save a new entry in the format

```bash
Host latrobe_2 # this is the shortcut name that you will use
  User ubuntu
  HostName 111.111.11.111 # modify this to be the IP address of the instance
  IdentityFile ~/.ssh/latrobe.key # modify this to be the name and location of the key associated with the instance
```

3. From the terminal, use the new shortcut to connect with ssh

```bash
ssh latrobe_2
```

4. The first time you connect, you will be asked to confirm that you want to continue connecting

```
The authenticity of host '111.111.11.11 (111.111.11.11)' can't be established.
ECDSA key fingerprint is SHA256:averylongstringofnumb3rsandletters
Are you sure you want to continue connecting (yes/no)?
```

5. After confirming, you will see information from the instance printed to the terminal. You are now logged into the shell environment of the instance