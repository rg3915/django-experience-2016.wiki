Você pode fazer um **fork**. E enviar **Pull Requests**.

## Como sincronizar o seu Fork com o repo principal

* Adicione um remote que aponte para o repositório de origem com o comando:

```bash
git remote add upstream https://github.com/rg3915/django-experience.git
```

* Agora você vai ter um remote chamado `origin` e o recém adicionado `upstream`. Para conferir digite

```bash
git remote -v
```

* Com o comando a seguir baixe as alterações do remote `upstream`.

```bash
git fetch upstream
```

* Vá para a branch `master`.

```bash
git checkout master
```

* Faça o merge da branch `master` com `upstream` no seu repositório local.

```bash
git merge upstream/master
```

* Envie suas alterações para o seu repositório.

```bash
git push
```

**Referências:**

[Configuring a remote for a fork][0]

[Syncing a fork][1]

[0]: https://help.github.com/articles/configuring-a-remote-for-a-fork/
[1]: https://help.github.com/articles/syncing-a-fork/