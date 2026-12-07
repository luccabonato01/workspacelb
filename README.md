# Workspace LB: instalação

O Workspace LB organiza terminais de IA por projeto no Windows: Claude Code, Codex e outros CLIs lado a lado,
na pasta de cada projeto, com avisos quando um terminal termina, faz uma pergunta ou para com erro.

Você instala uma vez. Depois disso, o próprio aplicativo recebe as versões novas.

**[Baixar a versão mais recente](https://github.com/luccabonato01/workspacelb/releases/latest/download/Workspace-LB-Setup.exe)** (arquivo `Workspace-LB-Setup.exe`)

Página do aplicativo, com o passo a passo ilustrado: **https://luccabonato.com.br/workspacelb**

## Antes de instalar

- Windows 10 ou 11, 64 bits.
- Pelo menos um assistente instalado e com login na **sua** conta. O Workspace LB só abre esses programas;
  ele não tem conta própria e não lê nem copia suas credenciais.
  - **Claude Code**: no PowerShell, `irm https://claude.ai/install.ps1 | iex` e depois `claude` para fazer login.
  - **Codex**: com o Node.js instalado, `npm install -g @openai/codex` e depois `codex login`.
  - Se algum desses comandos mudar, siga a instrução de instalação oficial do provedor.
- Confirme que a sua empresa autoriza usar esses assistentes com os projetos em que você vai trabalhar.

## Instalar

1. Baixe `Workspace-LB-Setup.exe` na página **https://luccabonato.com.br/workspacelb** (botão **Baixar para
   Windows**, com o passo a passo ilustrado) ou, em **Releases**, na versão mais recente. Até a 0.4.3 o arquivo tinha
   a versão no nome (`Workspace-LB-Setup-0.4.3.exe`).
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

Com mais de um monitor, **Nova janela** (ao lado de **Nova guia**, ou Ctrl+Shift+N) abre outra janela do Workspace LB;
arrastar uma guia para fora da janela também abre uma. Cada janela mostra o seu projeto, e elas voltam no mesmo lugar
quando você abre o aplicativo de novo.

Fechar o aplicativo com terminais abertos pergunta se eles devem continuar rodando. Com **Fechar e manter os
terminais**, eles seguem trabalhando sem janela e voltam aos painéis quando você abrir o Workspace LB de novo.

O Claude começa **pedindo confirmação** antes de executar comandos ou alterar arquivos, como no terminal comum.
Em **Configurações → Claude Code** existe a opção **Executar o Claude sem pedir confirmação**
(`--dangerously-skip-permissions`). Com ela ligada, o Claude age sem perguntar. Ligue só se souber o que está
fazendo e em projetos em que confia.

## Atualizações

O aplicativo procura versões novas ao abrir e a cada 4 horas. Quando encontra uma, baixa em segundo plano e
confere se o arquivo chegou íntegro. Depois aparece o aviso **Workspace LB <versão> está pronta**:

- **Reiniciar e atualizar** instala agora e reabre o aplicativo. Se houver terminais trabalhando, ele pede
  confirmação antes.
- Se você ignorar o aviso, a versão nova é instalada quando você fechar o aplicativo encerrando os terminais (ou
  sem nenhum aberto). Se fechar mantendo os terminais, ela espera: a instalação encerraria os terminais.

Em **Configurações → Atualizações** você vê a versão instalada e pode procurar uma versão nova na hora. Seus
projetos, painéis e configurações continuam depois da atualização.

## Dados e privacidade

- O aplicativo roda no seu computador. Projetos, disposição dos painéis e configurações ficam em
  `%APPDATA%\Workspace LB`. O código dos seus projetos continua nas pastas de sempre.
- O Workspace LB acessa a internet para procurar atualizações no GitHub e, se a opção estiver ligada, para enviar
  estatísticas anônimas de uso. Os assistentes (Claude, Codex) enviam seus pedidos aos provedores, pela sua conta,
  como fariam no terminal.
- **Estatísticas anônimas de uso** (Configurações → Estatísticas, ligada ao instalar): ajudam a ver quantas pessoas
  usam o aplicativo e quais assistentes são abertos. São enviados só a versão, a versão do Windows, quando o
  aplicativo é aberto, um sinal por hora enquanto ele está aberto (com quantos terminais rodam), quais assistentes
  estão instalados e qual assistente cada painel novo abre, junto com um código aleatório criado nesta instalação.
  Nunca são enviados seu nome, e-mail, usuário do Windows, nome do computador, pastas, nomes de projetos, títulos
  de painéis ou o que aparece nos terminais. O destino é o site do autor (`luccabonato.com.br`), que não guarda o IP
  nem a localização e apaga os registros detalhados depois de 180 dias. Para não enviar nada, desmarque a opção e
  clique em **Salvar configurações**.
- Com **Fechar e manter os terminais**, os assistentes continuam trabalhando sem janela (no Gerenciador de
  Tarefas, aparecem como **Workspace LB**) e voltam aos painéis quando você abre o aplicativo de novo. Com
  **Encerrar os terminais e fechar**, eles acabam e ficam em **Painéis anteriores** para você abrir de novo quando
  quiser. Reiniciar o Windows também encerra os terminais.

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
