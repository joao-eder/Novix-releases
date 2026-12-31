<p align="center">
  <img src="logo.png" width="160" alt="Novix">
</p>

<h1 align="center">Novix</h1>

<p align="center">
  Seus mensageiros e sistemas web numa barra lateral, num app só.<br>
  WhatsApp, Teams, Telegram, Slack, Gmail, Outlook ou qualquer endereço da web.
</p>

<p align="center">
  <a href="https://github.com/joao-eder/Novix-releases/releases/latest"><b>Baixar a versão mais recente</b></a>
</p>

---

## O que ele faz

- **Tudo numa janela**: cada serviço vira um ícone na barra lateral. Um clique troca de app, sem abas perdidas no navegador.
- **Qualquer site**: cole o endereço e o Novix busca o nome e o ícone sozinho. Funciona com sistemas internos, endereços de IP e certificados próprios.
- **Contas separadas**: cada app tem a sua sessão. Dá para ter dois WhatsApp ou dois Teams ao mesmo tempo.
- **Notificações e contadores**: avisos do sistema e o número de mensagens não lidas em cada app, na bandeja e na barra de tarefas.
- **Controle por app**: ative, silencie ou desligue as notificações de cada um com o botão direito.
- **Não perturbe**: silencia todos os apps de uma vez.
- **Tema claro e escuro**, zoom por app e atalhos de teclado.
- **Atualiza sozinho**: quando sai uma versão nova, aparece um botão no app. Ele baixa, instala e abre de novo, sem perder seus apps e logins.

## Download

Na página da [versão mais recente](https://github.com/joao-eder/Novix-releases/releases/latest), em **Assets**:

| Sistema | Arquivo |
| --- | --- |
| Windows 10 e 11 (64 bits) | `Novix-<versão>-windows-x64.msi` |
| macOS 12 ou mais novo, Apple Silicon (M1, M2, M3…) | `Novix-<versão>-mac-arm64.dmg` (até a 1.7.x) |
| macOS 12 ou mais novo, Intel | `Novix-<versão>-mac-x64.dmg` (até a 1.7.x) |
| Linux, Ubuntu/Debian e derivados (64 bits) | `Novix-<versão>-linux-amd64.deb` (até a 1.7.x) |

> A partir da **1.8.0** o Novix é escrito em Rust (o mesmo app, mais leve) e compilado primeiro para
> o Windows, por isso a versão nova traz só o `.msi`. Quem usa macOS ou Linux continua nas 1.7.x;
> no Windows o próprio app atualiza sozinho.

### Instalação

**Windows**: abra o `.msi`. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**.

**macOS**: abra o `.dmg` e arraste o Novix para **Aplicativos**. Na primeira vez, abra com **clique direito > Abrir**. Se o macOS disser que o app "está danificado", rode no Terminal:

```
xattr -cr /Applications/Novix.app
```

Esses avisos aparecem porque o Novix ainda não tem certificado de desenvolvedor da Microsoft e da Apple. O app não muda nada no sistema além da própria pasta.

**Linux** (Ubuntu, Debian e derivados): abra o `.deb` pelo gerenciador de arquivos ou, na pasta do arquivo, rode no terminal:

```
sudo apt-get install -y ./Novix-<versão>-linux-amd64.deb
```

Se você usava a versão Flatpak (até a 1.5.7), instale o `.deb` e abra o Novix: na primeira abertura ele adota seus apps e logins do Flatpak. Confira que está tudo lá e só então remova o antigo:

```
flatpak uninstall --delete-data com.chathub.app
```

## Atualizações

O Novix procura versões novas ao abrir e a cada 6 horas. Quando há uma, aparece um botão na barra lateral, acima da engrenagem. Também dá para procurar na hora em **Configurações > Geral > Atualizações**.

- **Windows**: o próprio app baixa, instala e abre de novo (1.8.0 ou mais). Nas versões 1.7.x o botão também atualiza sozinho no macOS e no Linux (Ubuntu/Debian, pede a senha do sistema).

Seus apps, logins e configurações ficam guardados no seu usuário e continuam lá depois de atualizar.

## Privacidade

O Novix não coleta dados nem tem servidor próprio. Cada app conversa direto com o serviço dele (WhatsApp, Teams…), como no navegador. A única coisa que o Novix consulta por conta própria é esta página, para saber se há versão nova.
