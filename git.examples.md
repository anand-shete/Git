### Git Reset

- Move history back 1 commit. Leave your code completely untouched
- All your changes are sitting in staging area ready to be committed again

```sh
git reset --soft HEAD~1
```

- Move history 1 commit back, but move changes into the working directory and empty staging area

```sh
git reset HEAD~1
```

- Move history 1 commit back, clear staging area and revert everything exactly to previous commit

```sh
git reset --hard HEAD~1
```
