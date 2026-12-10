# Guia do GHC: instalação e uso básico

Este guia apresenta o primeiro acesso, os controles da tela principal e as configurações do GHC. As capturas foram preparadas para documentação: código de autenticação e caminhos locais foram ocultados; conversas reais não foram publicadas.

## Instalar o GHC

1. Baixe o instalador **GHC-Setup.exe** na [página de releases](https://github.com/azevedosgustavo/GHC/releases).
2. Execute o instalador, escolha o diretório e selecione os atalhos desejados. O diretório padrão deste guia é <code>C:&#92;GHC</code>.
3. Ao concluir, abra o GHC pelo atalho ou por <code>C:&#92;GHC&#92;GHC.exe</code>.

O instalador requer **Windows Vista SP2 ou superior**. A pasta de instalação precisa permitir gravação; <code>C:&#92;GHC</code> pode exigir permissões adicionais. Para desinstalar, use as configurações de aplicativos do Windows ou <code>C:&#92;GHC&#92;uninstall.exe</code>. Salve seu trabalho antes de instalar ou desinstalar: o instalador pode encerrar processos chamados GHC.exe.

## Entrar com o GitHub

Na tela inicial, clique em **Entrar com GitHub**. O GHC inicia o login por código de dispositivo, abre a página oficial do GitHub e mostra um código temporário. Se necessário, use **Copiar código**; informe-o em github.com/login/device e autorize o acesso com uma conta que tenha acesso ao Copilot. O GHC aguarda a autorização e, ao concluir, carrega os modelos disponíveis para a conta.

Não compartilhe o código temporário nem o inclua em capturas públicas. Se cancelar ou deixar o código expirar, inicie o login novamente.

<p><img src="https://github.com/user-attachments/assets/b918af33-fc1a-42ef-8a63-1a304fc88919" width="720" alt="Tela de login do GHC" /></p>
<p><img src="https://github.com/user-attachments/assets/700386f2-28d4-4b55-b722-1991d1e350d7" width="720" alt="Autorização por código temporário, ocultado nesta captura" /></p>

## Tela principal

A área central mostra a conversa selecionada e, antes de começar, a pergunta **O que você quer fazer?**. O tema inicial acompanha o tema do Windows; o tema desta captura está escuro.

<p><img src="https://github.com/user-attachments/assets/3419cf71-40c4-4d51-a4f9-9088b94766ca" width="760" alt="Tela principal do GHC sem dados de conversa" /></p>

### Barra lateral e menus

- **Nova conversa** abre um rascunho para iniciar outra conversa.
- **Conversas** lista o histórico. Selecione uma conversa para abri-la; clique com o botão direito para arquivar ou excluir.
- **Arquivados / Ativos** alterna entre as conversas ativas e as arquivadas. O texto do botão indica para qual lista você pode alternar.
- O menu **GHC** abre **Configurações** e **Sobre**.
- O menu **Conversa** permite iniciar uma conversa, arquivar/desarquivar a selecionada, alternar entre ativos e arquivados e excluir a conversa selecionada.

Na versão em desenvolvimento, o botão **Sobre** também aparece no canto superior direito da tela principal. Veja [Sobre o GHC](#sobre-o-ghc).

Excluir uma conversa pede confirmação e remove seu histórico do GHC; o aplicativo também tenta remover cópias gerenciadas de anexos associados. Arquivar apenas a retira da lista ativa.

<p><img src="https://github.com/user-attachments/assets/c0bda1ee-e701-48b8-af7a-340cf6f107b7" width="430" alt="Menu GHC com Configurações e Sobre" /> <img src="https://github.com/user-attachments/assets/2ba5a281-30f9-42e1-8a37-b5c9827e6149" width="520" alt="Menu Conversa com ações para o histórico" /></p>

### Campo de mensagem, modelo e permissões

- **Campo de mensagem:** escreva o pedido. O GHC mostra as mensagens da conversa na área central.
- **Automático (GHC):** seleciona automaticamente um modelo usando os recursos e o pedido. Também é possível escolher um modelo disponível na lista; catálogo e disponibilidade podem mudar conforme a conta.
- **Modo de permissão:** selecione **Somente bate-papo**, **Manual** ou **Piloto automático** antes de enviar.
- **Chat temporário (somente nesta sessão):** quando marcado antes da primeira mensagem, mantém a conversa apenas em memória durante a sessão; ela não é gravada no histórico local. Essa opção só aparece antes de iniciar a conversa.
- **Anexar:** escolhe arquivos para enviar com a próxima mensagem. São aceitos, entre outros, texto UTF-8, imagens, PDF com texto, DOCX e XLSX; limite de 2 MiB por arquivo e 4 MiB por mensagem.
- **Limpar:** remove os anexos selecionados do rascunho; não apaga o histórico da conversa.
- **Enviar:** envia a mensagem. Enquanto o GHC está trabalhando, o botão muda para **Parar**; parar cancela entre etapas e não interrompe imediatamente uma chamada de rede ou comando já iniciado.

<p><img src="https://github.com/user-attachments/assets/85eeee5d-413f-4559-95f9-63c794f2dd09" width="430" alt="Lista de modelos disponíveis no momento da captura" /> <img src="https://github.com/user-attachments/assets/d1b8eee6-3098-4571-9ee5-f7c91baa576a" width="430" alt="Opções de modo de permissão" /></p>

| Modo | O que acontece |
| --- | --- |
| Somente bate-papo | Bloqueia ferramentas de comandos, mas ainda permite que o modelo leia arquivos dentro da pasta de trabalho. |
| Manual | O GHC pede confirmação para cada comando. Confira o comando, o caminho e os argumentos antes de permitir. |
| Piloto automático | Depois de ativado, executa comandos permitidos sem confirmação individual. Use apenas quando confiar na solicitação e no conteúdo envolvido. |

**Atenção:** comandos não são isolados na pasta de trabalho. Eles podem acessar ou alterar outros arquivos e usar a rede com as permissões do usuário. Ativar piloto automático como padrão também exige confirmação.

## Configurações

Abra **Configurações** pelo botão na parte inferior da barra lateral ou pelo menu **GHC**. Use **Salvar** para aplicar as alterações; **Cancelar** fecha a janela sem salvá-las. As páginas ficam no menu à esquerda.

### Geral

Define o modo padrão de permissão, o navegador aberto pelo GHC, instruções pessoais para novas conversas e o limite de contexto. O valor **0** significa sem limite. A escolha de navegador vale para links abertos pelo GHC, não altera o navegador padrão do Windows.

<p><img src="https://github.com/user-attachments/assets/c4812d84-171d-4ca7-80da-7a62b4f6c1ca" width="720" alt="Configurações gerais; instruções em branco e caminho do navegador" /></p>

### Aparência

Escolha **Sistema**, **Claro** ou **Escuro**. Sistema acompanha a aparência do Windows e é o padrão inicial. Também é possível ajustar a fonte do menu (8–24) e a fonte da conversa (8–30). A imagem mostra o tema Escuro selecionado.

<p><img src="https://github.com/user-attachments/assets/c22015cb-31e4-49fd-98b6-57a0a16d31f6" width="720" alt="Configurações de tema e fontes" /></p>

### Modelos

Escolha o modelo preferido ou **Automático (GHC)** e use **Atualizar modelos** para consultar a lista da conta. A mensagem de quantidade de modelos atualizados e os nomes exibidos são exemplos do momento da captura; podem mudar.

<p><img src="https://github.com/user-attachments/assets/c85d3281-2069-4061-a906-bd5c3e2a3e8b" width="720" alt="Configurações de modelo e atualização do catálogo" /></p>

### Pastas

**Pasta de arquivos do GHC** define onde ficam cópias gerenciadas de anexos de conversas permanentes. **Procurar...** escolhe outra pasta. **Pasta de trabalho da sessão** mostra a pasta usada para a conversa; **Alterar pasta de trabalho...** permite selecionar outra. Os caminhos da captura foram ocultados por privacidade.

<p><img src="https://github.com/user-attachments/assets/06cdb440-86dc-488c-922a-da2c5c1d7557" width="720" alt="Configurações de pastas com caminhos locais ocultados" /></p>

### Habilidades

A página lista as skills gerenciadas pelo usuário e permite revisar, adicionar um arquivo SKILL.md, descobrir uma pasta, ativar/desativar, remover e aplicar parâmetros enviados ao modelo. O seletor de arquivo filtra por SKILL.md.

A tela alerta que skills automáticas da pasta de instalação são diferentes: elas são carregadas automaticamente e são desativadas retirando o arquivo dessa pasta. Revise as fontes antes de adicionar ou ativar skills. Scripts não são isolados e podem ser executados pelas ferramentas de comando, conforme o modo de permissão.

<p><img src="https://github.com/user-attachments/assets/4a6d970c-1b27-487a-89c0-5db2aceaa8d9" width="720" alt="Configurações de habilidades" /></p>
<p><img src="https://github.com/user-attachments/assets/db9cad67-9fa0-4884-9ded-d1b283f6d1fc" width="600" alt="Seletor de arquivo filtrado para SKILL.md" /></p>

#### Inventário de aplicativos instalados

A partir da versão **0.1.3**, o instalador cria um inventário local inicial de aplicativos encontrados no Windows. A skill automática **sys-installed-apps** orienta o GHC a consultar e manter esse inventário para aproveitar ferramentas já instaladas. Por exemplo, você pode pedir uma tarefa que use uma ferramenta instalada; o GHC pode consultá-lo antes de procurar ou instalar outra. O inventário pode ficar desatualizado, então o caminho da ferramenta deve ser conferido antes do uso. O uso ou instalação de ferramentas depende do modo de permissão.

### Conta

Em **Configurações > Conta**, **Sair da conta** encerra a sessão e retorna à tela de login. **Sobre o GHC** abre a janela de informações do aplicativo.

<p><img src="https://github.com/user-attachments/assets/e2fc9d40-70b4-4661-9a1a-a88868f0d4b5" width="720" alt="Página Conta" /></p>

### Sobre o GHC

Na release atual, acesse **Sobre** pelo menu **GHC** ou em **Configurações > Conta**. A janela identifica o aplicativo e oferece o botão **Abrir projeto no GitHub**.

<p><img src="https://github.com/user-attachments/assets/4299cb95-fce7-4a42-854f-60a6f71205d0" width="390" alt="Janela Sobre da release atual" /></p>

**Novidade em desenvolvimento:** o novo Sobre já está no código, mas ainda não integra a release pública atual. Após sua publicação, também poderá ser aberto pelo botão **Sobre**, no canto superior direito da tela principal, além dos acessos anteriores.

<p><img src="https://github.com/user-attachments/assets/13a8b91e-2780-4d63-be37-8256f9b35d83" width="119" alt="Botão Sobre na tela principal da versão em desenvolvimento" /></p>

O novo Sobre apresenta a versão do Windows, a versão instalada do GHC e a última release pública consultada diretamente no GitHub. A consulta é feita em segundo plano; sem acesso ao GitHub, a janela informa a falha em vez de mostrar a versão instalada como se fosse a última disponível.

Os botões abrem a [Wiki](https://github.com/azevedosgustavo/GHC/wiki), o espaço de [dúvidas, problemas e melhorias](https://github.com/azevedosgustavo/GHC/discussions/57), o [site oficial](https://ghc-harness.vercel.app/) e o [repositório](https://github.com/azevedosgustavo/GHC). O acesso à licença fica desativado até que o documento Markdown seja publicado com conteúdo no GitHub.

<p><img src="https://github.com/user-attachments/assets/dbbd2e85-4cef-4e41-80a9-2c86a2b4cff0" width="760" alt="Novo Sobre e botão na tela principal, com conversas de teste" /></p>

Os números da captura são exemplos do momento em que ela foi feita. A exibição da versão do Windows não comprova compatibilidade testada em todas as versões do sistema.

## Bandeja do sistema

No menu do ícone do GHC na área de notificação, você pode:

- **Abrir:** mostrar a janela principal.
- **Verificar atualizações:** procurar uma versão mais recente.
- **Sair:** encerrar o aplicativo.

<p><img src="https://github.com/user-attachments/assets/d724b5f7-450f-4f0b-b6cc-976c0c005a10" width="360" alt="Menu da bandeja do sistema com as opções Abrir, Verificar atualizações e Sair" /></p>

### Baixar uma atualização

Quando uma versão nova estiver disponível, o GHC informa o número e pergunta se deseja baixar o instalador. Na captura, a versão oferecida é **v0.1.2**. Escolher **Sim** inicia o download; o instalador **não é executado automaticamente**. Depois do download, execute o setup manualmente quando estiver pronto.

<p><img src="https://github.com/user-attachments/assets/28b233b3-5f0d-469e-8a5e-36ec04b11288" width="500" alt="Aviso de atualização disponível com opção de baixar o instalador" /></p>

A partir da versão **0.1.3**, após executar o setup para atualizar uma instalação existente, o GHC apresenta as notas da versão quando consegue obtê-las no GitHub. Se elas não estiverem disponíveis, a atualização continua e mostra a mensagem **GHC foi atualizado**.

## Opções e conclusão do setup

Na tela do setup, confira a **pasta de instalação** e use **Procurar...** para escolher outra. Você também pode optar por criar atalhos no Menu Iniciar e na Área de Trabalho, fixar na barra de tarefas e iniciar com o Windows minimizado na bandeja. **Executar ao concluir** define se o GHC será aberto ao término.

A captura da versão **0.1.2** mostra <code>C:&#92;GHC</code>, os atalhos do Menu Iniciar e da Área de Trabalho marcados, e **Executar ao concluir** marcado; as opções de fixação na barra de tarefas e inicialização com o Windows estão desmarcadas. Esses estados ilustram aquela captura e não representam necessariamente os padrões de outras versões. Revise as escolhas antes de clicar em **Instalar**.

<p><img src="https://github.com/user-attachments/assets/0bd12b47-a277-4136-8de4-5bb2dbde542f" width="542" alt="Opções do setup: diretório, atalhos, inicialização e execução ao concluir" /></p>

### Runtime Python experimental

A partir da versão **0.1.3**, em Windows 8.1 ou superior, o setup oferece a opção **Usar a última versão do Python Runtime disponível para seu sistema operacional (Experimental)**. A opção vem **desmarcada**; marque-a antes de clicar em **Instalar** se quiser experimentar um runtime mais recente. A imagem abaixo é de uma captura anterior à release e mostra **0.1.2** na janela.

<p><img src="https://github.com/user-attachments/assets/4d8e1680-58db-429c-85a7-03ba613ebfad" width="541" alt="Setup do GHC com opção experimental de runtime Python desmarcada" /></p>

O **Python Runtime** permite que o GHC execute códigos e scripts Python.

Ao marcar essa opção, o instalador tenta usar uma versão mais recente do runtime, adequada ao seu Windows. O recurso é **experimental** e requer conexão com a internet.

### Andamento e conclusão

Durante o processo, a janela mostra o andamento. A imagem registra a etapa **Verificando dependências...**.

<p><img src="https://github.com/user-attachments/assets/14d130c0-e7c3-43f5-b35c-2db59c689c4c" width="546" alt="Setup em andamento, verificando dependências" /></p>

Ao terminar, aparece a mensagem **Instalação concluída**. Confirme em **OK** para fechar o aviso.

<p><img src="https://github.com/user-attachments/assets/69e2e75d-3b8a-45d4-b150-dcfe278811ad" width="638" alt="Mensagem de instalação concluída" /></p>