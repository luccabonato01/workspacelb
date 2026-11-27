# Workspace LB: instalação

O Workspace LB organiza terminais de IA por projeto no Windows: Claude Code, Codex e outros CLIs lado a lado,
na pasta de cada projeto, com avisos quando um terminal termina, faz uma pergunta ou para com erro.

Você instala uma vez. Depois disso, o próprio aplicativo recebe as versões novas.

**[Baixar a versão mais recente](https://github.com/luccabonato01/workspacelb/releases/latest)** (arquivo `Workspace-LB-Setup-<versão>.exe`)

## Antes de instalar

- Windows 10 ou 11, 64 bits.
- Pelo menos um assistente instalado e com login na **sua** conta. O Workspace LB só abre esses programas;
  ele não tem conta própria e não lê nem copia suas credenciais.
  - **Claude Code**: no PowerShell, `irm https://claude.ai/install.ps1 | iex` e depois `claude` para fazer login.
  - **Codex**: com o Node.js instalado, `npm install -g @openai/codex` e depois `codex login`.
  - Se algum desses comandos mudar, siga a instrução de instalação oficial do provedor.
- Confirme que a sua empresa autoriza usar esses assistentes com os projetos em que você vai trabalhar.

## Instalar

1. Em **Releases**, abra a versão mais recente e baixe `Workspace-LB-Setup-<versão>.exe`.
2. Abra o arquivo. O instalador não tem assinatura digital, então o Windows pode mostrar
   **"O Windows protegeu o computador"**. Clique em **Mais informações** e depois em **Executar assim mesmo**.
   Se a TI da empresa bloquear o arquivo, avise quem te passou o link.
3. Siga o instalador. Ele instala só para o seu usuário e não pede administrador.
4. Abra o **Workspace LB** pelo menu Iniciar ou pelo atalho da área de trabalho.

## Primeiro uso

1. **Abrir projeto** escolhe uma pasta sua. Cada projeto ocupa uma guia.
2. **Abrir Claude** ou **Abrir Codex** inicia o assistente na pasta do projeto. Em **Personalizar painéis**
   você escolhe quantos painéis de cada um quer abrir (até 12).
3. Em **Configurações**, **Executar diagnóstico** mostra quais assistentes foram encontrados.

O Claude começa **pedindo confirmação** antes de executar comandos ou alterar arquivos, como no terminal comum.
Em **Configurações → Claude Code** existe a opção **Executar o Claude sem pedir confirmação**
(`--dangerously-skip-permissions`). Com ela ligada, o Claude age sem perguntar. Ligue só se souber o que está
fazendo e em projetos em que confia.

## Atualizações

O aplicativo procura versões novas ao abrir e a cada 4 horas. Quando encontra uma, baixa em segundo plano e
confere se o arquivo chegou íntegro. Depois aparece o aviso **Workspace LB <versão> está pronta**:

- **Reiniciar e atualizar** instala agora e reabre o aplicativo. Se houver terminais trabalhando, ele pede
  confirmação antes.
- Se você ignorar o aviso, a versão nova é instalada quando você fechar o aplicativo.

Em **Configurações → Atualizações** você vê a versão instalada e pode procurar uma versão nova na hora. Seus
projetos, painéis e configurações continuam depois da atualização.

## Dados e privacidade

- O aplicativo roda no seu computador. Projetos, disposição dos painéis e configurações ficam em
  `%APPDATA%\Workspace LB`. O código dos seus projetos continua nas pastas de sempre.
- O Workspace LB não envia nada a servidor próprio. Ele acessa a internet só para procurar atualizações
  nesta página. Os assistentes (Claude, Codex) enviam seus pedidos aos provedores, pela sua conta, como fariam
  no terminal.
- Fechar o aplicativo encerra os terminais. Ao reabrir, eles aparecem em **Painéis anteriores** para você
  abrir de novo quando quiser.

## Desinstalar

Abra **Configurações do Windows → Aplicativos → Aplicativos instalados → Workspace LB → Desinstalar**. Seus dados
em `%APPDATA%\Workspace LB` são mantidos. Apague essa pasta se não for reinstalar.

## Problemas comuns

| Situação | O que fazer |
| --- | --- |
| "O Windows protegeu o computador" | **Mais informações → Executar assim mesmo** (instalador sem assinatura digital) |
| Assistente "Não encontrado" | Instale o CLI, abra um terminal novo e confira se `claude --version` ou `codex --version` funciona; depois **Executar diagnóstico** |
| Assistente abre, mas não responde | Faça login no próprio CLI (`claude`, `codex login`) e veja a mensagem dele no painel |
| "Não foi possível procurar atualizações" | Sem internet ou GitHub bloqueado pela rede da empresa; o aplicativo tenta de novo depois |
| Atalho de teclado não responde | Com o foco dentro de um terminal, as teclas vão para o CLI; clique na guia ou na barra antes |

---

Este repositório guarda só os instaladores do Workspace LB; o aplicativo instalado consulta as Releases daqui para se atualizar.
