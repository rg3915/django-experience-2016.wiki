Com o [pyenv](https://github.com/yyuu/pyenv-installer) você pode instalar várias versões do Python no seu sistema operacional.

## Instalando o pyenv no Ubuntu

* Instalação de pacotes básicos

```console
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev
wget curl llvm libncurses5-dev
```

* Instalação do [pyenv](https://github.com/yyuu/pyenv-installer)

```console
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
```

* Adicionar no arquivo `~/.bashrc`

```bash
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

* Carregar as atualizações

```console
source ~/.bashrc
```

* Listar as versões do python que podem ser instaladas

```console
pyenv install -l
```

* Instalar a versão 3.5.0 do python

```console
pyenv install 3.5.0
```

* Listar as versões do python instaladas no sistema

```console
pyenv versions
```

* Tornar a versão 3.5.0 do python a default

```console
pyenv global 3.5.0
```

* Verificar como ficou após o comando acima

```console
pyenv versions
```

* Para verificar a versão do Python

```console
python -V
```
