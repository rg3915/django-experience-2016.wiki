Com o [pyenv](https://github.com/yyuu/pyenv-installer) você pode instalar várias versões do Python no seu sistema operacional.

## Instalando o pyenv no Ubuntu

* Instalação de pacotes básicos

```console
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev
sudo apt-get install -y wget curl llvm libncurses5-dev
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

* Instalar a versão 3.6.1 do python

```console
pyenv install 3.6.1
```

* Listar as versões do python instaladas no sistema

```console
pyenv versions
```

* Tornar a versão 3.6.1 do python a default

```console
pyenv global 3.6.1
```

* Verificar como ficou após o comando acima

```console
pyenv versions
```

* Para verificar a versão do Python

```console
python -V
```

## Instalando o pyenv no Mac OS

```console
~$: git clone https://github.com/yyuu/pyenv.git ~/.pyenv
```

se vc estiver usando o bash normal do mac só fazer

```console
~$: echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile 
~$: echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
~$: echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
```

na documentação do pyenv manda fazer o comando abaixo para reiniciar o shell

```console
~$: exec $SHELL
```

porém no meu caso esse comando acima não funcionou, ele não deu o reload nas novas variáveis que imputamos no shell portanto eu fiz

```console
~$: source ~/.bash_profile
~$: echo $PATH /Users/seunomedeusuario/.pyenv/shims:/Users/seunomedeusuario/.pyenv/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
~$: echo $PYENV_ROOT /Users/seunomedeusuario/.pyenv
```

para ver quais versoes do python tem instaladas na sua maquina digite:

```console
~$: pyenv versions
```

se quiser instalar a versao mais nova do python:

```console
~$: pyenv install 3.6.1
```

depois configure a versão nova (3.6.1):

```console
~$: pyenv global 3.6.1
```