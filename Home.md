# Instruções para clonar repositório

## Pré-requisitos

## GIT

#### GNU/Linux

Em sistemas GNU/Linux você pode utilizar o instalador de pacotes da sua distribuição, conforme instruções contidas no [site](https://git-scm.com/downloads/linux)


#### Windows

Acesse o site do [GIT](https://git-scm.com/) e faça o [download](https://git-scm.com/downloads/win) do software.


### Chave SSH
Agora temos que criar as chaves SSH, para possibilitar a sincronização do repositório com o GitHub, para sincronização dos arquivos de tradução.

#### GNU/Linux
Abra o terminal e insira o seguinte comando para criar a chave SSH

`# ssh-keygen -t ed25519 -C "seu_email@dominio.com"  `

Para sistemas antigos que não suportam a criação de chaves ED25519, poderá executar o seguinte comando:

`# ssh-keygen -t rsa -b 4096 -C "seu_email@dominio.com"`

Durante a criação da chave será solicitada uma senha para a chave SSH.

A chave SSH será criada na pasta ~/.ssh/, agora navegue até a pasta com o seguinte comando e liste os arquivos:

```bash
# cd ~/.ssh
# ls
# id_ed25519  id_ed25519.pub
```

Você verá que foram criados 2 arquivos, sendo um destes a chave privada (id_ed25519) e o outro a chave pública (id_ed25519.pub)

#### Windows

Após a instalação do software, abra o terminal do Git Bash

![Open Git Bash](https://github.com/LibreOffice/LOGuidesBR/blob/master/img/open_gitbash_windows.png)

![Terminal Git Bash](https://github.com/LibreOffice/LOGuidesBR/blob/master/img/Git-Bash-Windows.png)

![Git Bash Right Buttom](https://github.com/LibreOffice/LOGuidesBR/blob/master/img/git-bash-here-right-click.png)

No terminal do Git Bash digite o seguinte comando:

`# ssh-keygen -t ed25519 -C "seu_email@dominio.com"  `

Para sistemas antigos que não suportam a criação de chaves ED25519, poderá executar o seguinte comando:

`# ssh-keygen -t rsa -b 4096 -C "seu_email@dominio.com"`

Durante a criação da chave será solicitada uma senha para a chave SSH.

A chave SSH será criada na pasta ~/.ssh/, agora navegue até a pasta com o seguinte comando e liste os arquivos:

```bash
# cd $HOME/.ssh
# dir
# id_ed25519  id_ed25519.pub
```

## GITHUB
Agora abra o navegador e faça login no site [GitHub](https://github.com/)

No canto superior direito clique no ícone do perfil e vá em Settings ou Configurações.

Na aba lateral esquerda clique em SSH and GPG Keys

Agora clique em New SSH Key e aparecerá a tela abaixo:

![New Key SSH](https://github.com/LibreOffice/LOGuidesBR/blob/master/img/new_key_ssh.png)

Agora exiba o conteúdo da chave pública e copie para inserir no GitHub

```bash
# cat id_ed25519.pub
```

Copie todo o conteúdo da chave pública para que seja inserido no GitHub

Agora abra o navegador e faça login no site https://github.com/

No canto superior direito clique no ícone do perfil e vá em Settings ou Configurações.

Na aba lateral esquerda clique em SSH and GPG Keys

Agora clique em New SSH Key e aparecerá a tela abaixo:
## Clonar o repositório. 

### Clonar manualmente

Clone o repositório numa pasta de trabalho. Por exemplo, `$HOME/Documentos`. Navegue até a pasta e comande

`git clone ssh://git@github.com/LibreOffice/LOGuidesBR `

A clonagem cria uma pasta de nome `LOGuidesBR` na pasta de trabalho (por exemplo, `$HOME/Documentos` )

Nota: **NÃO** clone o repositório com https://.  Use sempre o ssh:// . 

Se for pedida a chave SSH, informe a senha de sua chave privada.

### Clonar no OmegaT

No OmegaT, abra o projeto de equipe. Preencha os campos da autenticação:

URL: ssh://git@github.com/LibreOffice/LOGuidesBR

Se for pedida a chave SSH, informe a senha de sua chave privada.

Pasta de destino: o OmegaT sugere uma pasta de nome `LOGuidesBR` na pasta raiz ($HOME) de seu usuário local. Pode ser colocada em `$HOME/Documentos` .

## Considerações

No OmegaT, o processo de baixar e subir or arquivos para o github é transparente. As mudanças (push) são atualizadas automaticamente.

O emprego de https:// exige usuário e senha de acesso ao github, porém o github não dá acesso a um terminal. Evite https e use o ssh://




Para tradução do arquivos utilizando o [OmegaT](https://omegat.org/) será necessário cria



### OmegaT
Para tradução do arquivos utlizando o Omegaserá necessário cria


Para para 

