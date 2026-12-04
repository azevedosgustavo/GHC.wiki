# Guia rápido do GHC

O GHC é um aplicativo desktop para conversar com o GitHub Copilot e trabalhar com arquivos da pasta de trabalho. Esta página apresenta instalação, autenticação e os recursos básicos da interface. As opções exatas podem variar conforme a versão instalada.

## Instalar

1. Baixe **GHC-Setup.exe** na [página de releases](https://github.com/azevedosgustavo/GHC/releases).
2. Execute o instalador e escolha o diretório. O padrão usado neste guia é `C:\GHC`.
3. Selecione os atalhos desejados e conclua a instalação.
4. Abra o GHC pelo atalho criado ou por `C:\GHC\GHC.exe`.

O diretório escolhido precisa permitir gravação; `C:\GHC` pode exigir permissões adicionais. Para desinstalar, use as configurações de aplicativos do Windows ou execute `C:\GHC\uninstall.exe`. Salve o trabalho antes de instalar ou desinstalar: o instalador pode encerrar processos chamados `GHC.exe`.

## Autenticar com o GitHub

1. Abra o GHC e clique em **Entrar com GitHub**.
2. O aplicativo inicia a autenticação por código de dispositivo, abre a página oficial do GitHub e mostra um código temporário.
3. Na página aberta, entre na sua conta GitHub com acesso ao Copilot e informe o código para autorizar o GHC.
4. Aguarde o aplicativo concluir a conexão e carregar os modelos disponíveis para a conta.

O GHC não pede a senha na própria janela. Não compartilhe o código temporário com outras pessoas. Se a autenticação for cancelada ou expirar, inicie o processo novamente pelo botão de login.

## Tela principal

- **Barra lateral:** iniciar conversa, navegar pelo histórico, mostrar conversas arquivadas e abrir configurações. Clique com o botão direito numa conversa para ver opções de arquivar ou excluir.
- **Cabeçalho da conversa:** mostra a conversa atual e o estado da operação.
- **Modelo:** o padrão é **Automático (GHC)**; também é possível escolher um modelo disponível manualmente. A disponibilidade depende da conta e do serviço.
- **Modo de permissão:** escolha **Somente bate-papo**, **Manual** ou **Piloto automático** antes de enviar uma solicitação.
- **Campo de mensagem:** escreva o pedido, anexe arquivos compatíveis se necessário e clique em **Enviar**. Durante uma operação, o botão pode ser usado para pedir que o GHC pare entre etapas.

### Entenda os modos de permissão

| Modo | Comportamento |
| --- | --- |
| Somente bate-papo | Bloqueia ferramentas de comandos, mas ainda permite ler arquivos dentro da pasta de trabalho. |
| Manual | Solicita confirmação para cada comando que o modelo quer executar. Revise comando e caminho antes de confirmar. |
| Piloto automático | Depois de ativado, executa comandos permitidos sem confirmação individual. Use somente quando confiar no pedido e no conteúdo envolvido. |

**Atenção:** comandos não são isolados na pasta de trabalho. Podem acessar ou alterar outros arquivos e usar a rede com as permissões do usuário. O botão Parar não interrompe imediatamente uma chamada de rede ou comando já iniciado.

## Fluxo básico

1. Confirme a pasta de trabalho indicada pelo GHC; altere-a se o projeto estiver em outro local.
2. Escolha um modelo e o modo de permissão adequado. Para começar com mais segurança, mantenha **Somente bate-papo** ou use **Manual**.
3. Inicie uma conversa, descreva o que precisa e inclua o contexto necessário.
4. Se anexar arquivos, confira os itens selecionados antes de enviar. O limite é de 2 MiB por arquivo e 4 MiB por mensagem; os formatos compatíveis incluem texto UTF-8, imagens, PDF com texto, DOCX e XLSX.
5. Leia a resposta. No modo Manual, confira cada comando proposto antes de autorizar sua execução.

## Configurações

Abra **Configurações** pelo botão na barra lateral ou pelo menu **GHC**. As páginas disponíveis são:

- **Geral:** modo de permissão padrão, navegador usado pelo GHC, instruções pessoais para novas conversas e limite de contexto.
- **Aparência:** tema do sistema, claro ou escuro; tamanho das fontes do menu e da conversa.
- **Modelos:** modelo preferido e atualização da lista de modelos da conta.
- **Pastas:** pasta para arquivos e anexos gerenciados e pasta de trabalho da sessão.
- **Habilidades:** revisar, ativar ou desativar habilidades locais. Use somente conteúdo de fontes confiáveis; instruções de habilidades podem influenciar o modelo.
- **Conta:** sair da conta e abrir a tela Sobre.

## Checklist manual inicial

Marque cada item somente depois de executá-lo no ambiente que deseja validar:

- [ ] Instalar o setup e abrir o GHC pelo atalho ou executável.
- [ ] Entrar com GitHub e confirmar que a lista de modelos carrega.
- [ ] Iniciar uma conversa em **Somente bate-papo** e confirmar que a resposta aparece.
- [ ] Em **Manual**, verificar que uma solicitação de comando aguarda confirmação antes de executar.
- [ ] Abrir cada página de Configurações e confirmar que os controles descritos aparecem.
- [ ] Fechar e reabrir o aplicativo; confirmar que a sessão e preferências esperadas permanecem.
- [ ] Sair da conta e confirmar que o GHC volta à tela de autenticação.

Esta checklist ainda não registra resultados de execução. Registre junto dos resultados a versão do GHC, a edição/versão do Windows e a arquitetura usados. Capturas de tela serão adicionadas após validar os fluxos em um perfil de demonstração sem dados pessoais.
