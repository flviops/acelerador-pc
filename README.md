# Acelerador PC

Programa gratuito para Windows 11 que desinstala programas, limpa arquivos inúteis e corrige o que deixa o computador pesado. Ele mostra antes o que vai fazer, só age depois da sua confirmação e registra cada resultado.

**[⬇ Baixe a versão mais recente](https://github.com/flviops/acelerador-pc/releases/latest)** · [English](#english)

![Ferramentas do Windows, reunidas em uma tela](imagens/ferramentas.png)

![Limpador de Histórico, no tema escuro](imagens/historico.png)

![Ajuda do programa](imagens/ajuda.png)

## O que ele faz

**Desinstalador**
- Desinstala programas, um a um ou em fila, e procura as sobras: pastas, chaves do Registro, atalhos e tarefas.
- Desinstalação Forçada, para quando o desinstalador do programa não existe ou falha.
- Monitora uma instalação, para saber depois o que ela criou.
- Remove aplicativos da loja e extensões de navegador.
- Modo Caçador: aponte para uma janela e descubra de que programa ela é.
- Grupos, comentários e ícones seus na lista de programas; colunas que você escolhe, cópia e exportação.

**Ferramentas**
- Gerenciador de Inicialização: desative o que abre junto com o Windows e retire o que aponta para arquivo que não existe mais.
- Limpador de Arquivos Inúteis e Limpador de Histórico (navegadores, Windows e Office).
- Exclusão Irreversível e Removedor de Evidências, para dificultar a recuperação do que foi apagado. Em SSD não há garantia.
- Atalhos para as ferramentas do próprio Windows.

**Acelerador**
- Limpeza de temporários e caches, restos de programas, plano de energia e efeitos visuais.
- Drivers e atualizações de programas, por fontes oficiais: Windows Update, WinGet, Catálogo da Microsoft e Lenovo.
- Indícios: aponta programas sem assinatura ou com memória que só cresce. São motivos de atenção, não um antivírus.
- Aviso de versão nova do próprio programa. A instalada baixa, confere e instala quando você pede; a portátil abre a página da versão.

## Antes de usar

- **Leia a Descrição de cada item antes de marcar.** Parte das ações se desfaz pelo Histórico; outras não têm volta, como desinstalar um programa, esvaziar a Lixeira ou usar a Exclusão Irreversível. A tela avisa.
- **Tenha cópia de segurança** do que é importante.
- **O programa é novo e foi usado em um só computador.** Os testes automáticos passam, mas várias ações foram exercitadas só com arquivos, chaves e programas de teste. Entre elas estão a desinstalação de programas reais e as que pedem administrador. Comece pelo que pode ser desfeito e crie um ponto de restauração.
- Ele não desativa o antivírus, o Firewall nem o Windows Update, e não faz "limpeza geral" do Registro.

## Baixar e instalar

Em **[Releases](https://github.com/flviops/acelerador-pc/releases/latest)**, escolha um dos dois:

- **`AceleradorPC-<versão>-instalador.exe`** (recomendado): instala em Arquivos de Programas e pede autorização de administrador.
- **`AceleradorPC-<versão>-portatil.zip`**: sem instalação. Descompacte a pasta inteira e abra `AceleradorPC.exe`. Os dados ficam na própria pasta.

**Aviso do Windows.** O programa não é assinado digitalmente, então o Windows pode mostrar *"O Windows protegeu o computador"*. Confira o SHA-256 do arquivo, publicado em cada versão, e clique em **Mais informações → Executar assim mesmo**.

**Verificação por antivírus.** Os dois arquivos da versão 2.2.0 foram analisados no VirusTotal em 27/12/2026:

- **[Versão portátil](https://www.virustotal.com/gui/file/187dde7e23184f39391c65ec3475e4612df2bf5a02a2c6b6893bc1b1974fb329)**: nenhum dos 64 antivírus acusou.
- **[Instalador](https://www.virustotal.com/gui/file/1f5f0dfc833091d5015b09f34487dbc03ae4995bcd855e9c5f5f3b441eca4f94)**: 58 de 59 não acusaram nada, entre eles Microsoft, Kaspersky, ESET e Malwarebytes. Um, o DeepInstinct, o marcou como malicioso. Ele não acusou a versão portátil, que leva o mesmo programa. Por isso acreditamos que seja alarme falso, comum em instaladores novos e sem assinatura digital.

O resultado pode mudar com o tempo; os relatórios mostram o atual.

Requisitos: Windows 11 de 64 bits. Não precisa instalar o .NET. A interface é só em português.

## Encontrou um problema?

Conte em **[Issues](https://github.com/flviops/acelerador-pc/issues/new)** (precisa de conta gratuita no GitHub). Ajuda saber:

- a versão do programa, que aparece na tela Sobre, e se é a instalada ou a portátil;
- o que você fez, o que esperava e o que aconteceu.

Os relatos são públicos: antes de enviar imagens ou textos, retire nomes, pastas pessoais e outros dados seus. Sugestões também são bem-vindas.

## Privacidade

O programa não envia seu nome, seus arquivos nem estatísticas de uso. Ao abrir, no máximo uma vez por dia, ele pergunta ao GitHub se há versão nova, sem enviar nada sobre você além do que toda conexão leva: o endereço IP. Para desligar, desmarque **Avisar quando houver versão nova** em Opções. Baixar e instalar a versão nova, só a seu pedido.

Fora isso, ele consulta a internet quando você clica em Verificar atualizações, no menu, em Procurar em Drivers (vai o código do modelo das peças, sem número de série) e em Atualizações de programas (pelo WinGet, da Microsoft). Páginas da Web, inclusive a de doação, só abrem quando você clica.

## Apoie o projeto

O programa é gratuito e todos os recursos funcionam sem pagar. Se ele ajuda no seu computador, considere uma doação opcional:
**[Doar pelo PayPal](https://www.paypal.com/donate/?business=KS4RM7ZP3CCGA&no_recurring=0&currency_code=USD)**

## Termos

Uso gratuito em quantos computadores quiser. Você pode repassar o pacote original, sem alteração e com a pasta `legal`. Não pode vender nem distribuir cópias alteradas. O código-fonte não é público. Termos completos em [legal/LICENCA.txt](legal/LICENCA.txt); componentes de terceiros em [legal/TERCEIROS.txt](legal/TERCEIROS.txt).

Projeto independente, sem vínculo com a Microsoft. Windows é marca da Microsoft.

© 2026 Flávio P Silva.

---

## English

Acelerador PC is a free Windows 11 tool that uninstalls programs and their leftovers, cleans junk files and manages startup items. **The interface is in Portuguese only.** It shows what it will do, acts only after you confirm, and logs every result.

Some actions cannot be undone, and the program is new and has been used on a single computer: back up important files first. It is not digitally signed, so check the SHA-256 listed in each [release](https://github.com/flviops/acelerador-pc/releases/latest). VirusTotal reports for 2.2.0 (2026-12-27): [portable](https://www.virustotal.com/gui/file/187dde7e23184f39391c65ec3475e4612df2bf5a02a2c6b6893bc1b1974fb329), 0 of 64 engines; [installer](https://www.virustotal.com/gui/file/1f5f0dfc833091d5015b09f34487dbc03ae4995bcd855e9c5f5f3b441eca4f94), 1 of 59 (DeepInstinct), which we believe is a false positive. When it opens, at most once a day, it asks GitHub whether there is a new version; nothing about you is sent beyond your IP address, and you can turn this off in Opções. Updates are downloaded and installed only when you ask. Found a problem? [Open an issue](https://github.com/flviops/acelerador-pc/issues/new); issues are public, so leave out personal data. Not affiliated with Microsoft. If it helps you, you can [donate with PayPal](https://www.paypal.com/donate/?business=KS4RM7ZP3CCGA&no_recurring=0&currency_code=USD).
