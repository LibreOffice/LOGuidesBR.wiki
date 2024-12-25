# Instruções para clonar repositório

1. Carregar chave SSH no github. Ver `https://github.com/settings/keys` no seu login.

* Authentication keys

* Signing key.

Podem ser a mesma chave para as duas operações

Usei id_ed25519 que eu ja tinha para o gerrit.libreoffice.org. 

Mas se tiver de criar uma nova chave use o comando ssh-keygen no linux

`https://www.ssh.com/academy/ssh/keygen#choosing-an-algorithm-and-key-size`

Colar a chave publica nos campos de Autenticação e Assinatura nas configurações do usuário.

1. Clonar o repositório. 

`git clone ssh://git@github.com/LibreOffice/LOGuidesBR `

pode ser também 

`git clone https://github.com/LibreOffice/LOGuidesBR`
