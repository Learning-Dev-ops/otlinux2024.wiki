Welcome to the otlinux2024 wiki!

1) Generate ssh key for github account:
```
sh-keygen -t rsa -b 4096 -C "some-usefull-comment_for-example_email"
```
2) Import ssh key file (private) to keepassxc attachment and using password as passphrase, check output - public key should be displayed
3) Check adding key to ssh-agent:
```
ssh-add -l
```
key shoould be listed if keepassxc unlocked and key autoadd marked (or adding manual)

4) Config ~/.ssg/config:
```
Host github.com/full-path/to-some-your-repo
  Hostname github.com
  user git
  IdentitiesOnly yes
  IdentityFile ~/.ssh/created-public-file.pub
  ForwardAgent yes
```
5) Test connection:
```
ssh -T git@github.com/full-path/to-some-your-repo
```
should be return something like: `Hi 'You-name-github-acc'! You've successfully authenticated, but GitHub does not provide shell access`