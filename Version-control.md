# How to clone your repository
## Clone a project repository in your linux desktop client

1. Generate a new rsa key.

```bash
ssh-keygen -N "" -t rsa -b 4096 -f kooplex_gitlab_rsa
```

2. Upload the public part of your new key in the gitlab as an additional key, named `kooplex_gitlab_rsa.pub`

3. Make sure to edit ssh client configuration file in your home folder `.ssh/config` file to contain the following lines. The IdentityFile property should point to the absolute path of your private instance of the new RSA key `kooplex_gitlab_rsa`.

```bash
Host kooplexgit
        User git
        HostName kooplex.vo.elte.hu
        IdentityFile <YOUR_PRIVATE_RSA_FILE>
        Port 22222
```

4. clone a project repository paying attention to indicate who the project owner is and do not forget to append `.git` as an extensio to the project name.

```bash
git clone kooplexgit:<PROJECT_OWNER>/<PROJECT_NAME>.git
```