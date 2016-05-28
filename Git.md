## Branchs

### Criando uma nova branch

```bash
git checkout -b [name]
git checkout -b mybranch
git add .
git commit -m "message"
git push origin mybranch
```

### Atualizando a master

```bash
git checkout master
git merge mybranch
git branch
git pull
```

### Deletando a branch

```bash
git branch -D mybranch
git branch
```