<img width="2560" height="1280" alt="Main" src="https://github.com/user-attachments/assets/31ef0d9e-50ed-43ec-a24b-8af3b564d2cf" />

Sambarilove é um cliente de WahtsApp para Linux (base Fedora, base Debian, base Arch e também para FreeBSD.

O nome é uma brincadeira com o bordão de um personagem da antiga Escolinha do Professor Raimundo, chamado Seu Armando Volta, interpretado pelo ator David Pinheiro.

# Sambarilove: guia de instalação

Versão 0.3.0 · Cliente não oficial para o WhatsApp Web, sem vínculo com o WhatsApp ou a Meta

## Antes de começar

| Sistema | Arquivo |
| --- | --- |
| Fedora e Bazzite | `sambarilove-0.3.1-1.noarch.rpm` |
| Debian e Ubuntu | `sambarilove_0.3.1-1_all.deb` |
| Arch e derivados | `sambarilove-0.3.1-1-any.pkg.tar.zst` |
| FreeBSD | `sambarilove-0.3.1.pkg` |

Você precisa de acesso de administrador, internet e um celular com WhatsApp. Abra o terminal na pasta onde o arquivo foi salvo, por exemplo com `cd ~/Downloads`.

Os pacotes não são assinados e ainda não foram testados em execução. Instale apenas arquivos obtidos de uma fonte em que você confia.

## Fedora

Instale o pacote. O `dnf` baixa as dependências:

```bash
sudo dnf install ./sambarilove-0.3.1-1.noarch.rpm
```

Para conferir a instalação:

```bash
rpm -q sambarilove
```

Para remover:

```bash
sudo dnf remove sambarilove
```

## Bazzite

O Bazzite é um sistema imutável, por isso o pacote é adicionado em camada com `rpm-ostree` e só passa a valer depois de reiniciar.

Instalação nova:

```bash
sudo rpm-ostree install ./sambarilove-0.3.1-1.noarch.rpm
systemctl reboot
```

Para conferir os pacotes em camada:

```bash
rpm-ostree status
```

Para remover:

```bash
sudo rpm-ostree uninstall sambarilove
systemctl reboot
```

Se o sistema apresentar problema após a instalação, volte ao estado anterior com `sudo rpm-ostree rollback` e reinicie.

## Debian e Ubuntu

Requer Debian 13 ou Ubuntu 24.04 em diante, por causa do GTK 4.10 e do WebKitGTK 6.0.

```bash
sudo apt update
sudo apt install ./sambarilove_0.3.1-1_all.deb
```

O `./` é obrigatório: sem ele, o `apt` procura o pacote nos repositórios.

Para conferir e para remover:

```bash
dpkg -s sambarilove
sudo apt remove sambarilove
```

## Arch Linux e derivados

Vale para Arch, CachyOS e outros derivados. Atualize o sistema antes, para evitar uma atualização parcial:

```bash
sudo pacman -Syu
sudo pacman -U ./sambarilove-0.3.1-1-any.pkg.tar.zst
```

Para conferir e para remover:

```bash
pacman -Qi sambarilove
sudo pacman -Rs sambarilove
```

## FreeBSD

O pacote não declara dependências, então instale-as primeiro. Execute os comandos como root:

```sh
pkg update
pkg install python311 py311-gobject3 gtk4 webkit2-gtk_60 gstreamer1-plugins gstreamer1-plugins-good gstreamer1-plugins-bad
pkg add ./sambarilove-0.3.0.pkg
```

Você precisa de um ambiente gráfico já configurado. O aplicativo usa o Python 3.11.

Para conferir e para remover:

```sh
pkg info sambarilove
pkg delete sambarilove
```

## Primeiro uso

1. Abra o **Sambarilove** pelo menu de aplicativos ou digite `sambarilove` no terminal, como usuário comum.
2. No celular, abra **WhatsApp > Dispositivos conectados > Conectar dispositivo**.
3. Escaneie o QR code exibido na janela.
4. Permita o microfone quando for gravar um áudio. A câmera fica bloqueada pelo aplicativo.

## Solução de problemas

- **O aplicativo não abre:** execute `sambarilove` no terminal e guarde a mensagem de erro.
- **Áudio não grava:** verifique o microfone nas configurações de som do sistema.
- **WhatsApp Web recusa o navegador:** anote a mensagem exibida. Pode ser necessário atualizar o aplicativo.
- **Dependência não encontrada:** atualize a lista de pacotes e confira se a versão do sistema é compatível.

## Dados do usuário

A sessão fica em `~/.local/share/sambarilove` e o cache em `~/.cache/sambarilove`. Remover o pacote não apaga essas pastas.

Para apagar a sessão, primeiro desconecte o dispositivo pelo celular, feche o aplicativo e então execute:

```bash
rm -rf ~/.local/share/sambarilove ~/.cache/sambarilove
```
