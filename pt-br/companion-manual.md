---
title: Manual do Van Der Play Companion
---
# Manual do Van Der Play Companion

O Companion PC é o aplicativo para Windows do [Tracker](tracker-manual.md). Use-o para preparar uma placa nova, atualizar um Tracker já instalado, personalizar as artes dos heróis e guardar cópias de partidas. O executável inclui o firmware, o catálogo base de heróis e as ferramentas de gravação via USB. As capturas mostram a interface do Windows com dados de exemplo.

## Instalar o firmware em uma placa nova

![Janela Install Firmware centralizada sobre o Companion, com as opções de bootloader e Fabrary](../images/companion/install-firmware.png)

1. Abra o executável versionado do **Companion PC**, como **Companion PC - 0.10.0.exe**. Conecte a LCDWIKI ES3C28P com um cabo USB de dados. Insira um cartão microSD em FAT32 se quiser prepará-lo durante a instalação.
2. Selecione a porta COM da placa e abra **Maintenance → Tracker Firmware → Install Firmware**. Deixe **Already in bootloader mode** desmarcado para entrar no modo de bootloader automaticamente via USB. Passe o cursor ou navegue até os ícones de ajuda para ver detalhes sobre esse modo e a importação opcional do Fabrary.
3. Se a placa estiver vazia, prossiga com a instalação. Se detectar outro firmware, o Companion pede permissão para apagar toda a memória flash interna, incluindo o firmware de fábrica e seus dados. Se detectar o firmware do Tracker, deixe o Tracker na tela inicial e use **Update Firmware**.
4. Se a porta não aparecer ou a entrada automática falhar, mantenha **BOOT** pressionado enquanto pressiona **RESET** ou reconecta o USB. Solte **BOOT**, clique em **Refresh Ports**, selecione a porta e tente novamente com **Already in bootloader mode** marcado.
5. Mantenha o USB conectado enquanto o Companion grava o firmware e a imagem LittleFS. Após a reinicialização, calibre a tela sensível ao toque se solicitado e volte à tela inicial para que o Companion verifique a versão instalada e o catálogo base. O Tracker mostra a tela de conexão USB enquanto consulta o dispositivo ou grava dados. Se a placa continuar no bootloader após a gravação, pressione **RESET** com **BOOT** solto.
6. Em seguida, o Companion prepara as pastas em `/vdp` no cartão. Se a preparação falhar, insira um cartão em FAT32 ou faça uma cópia dos arquivos e formate-o em FAT32 no computador. Escolha **Retry** para tentar de novo ou **Cancel** para pular a etapa. Você pode inserir um cartão depois e deixar que o primeiro envio de arte crie as pastas.
7. Com **Import the current catalog from Fabrary** marcado, o Companion tenta baixar e instalar a lista mais recente de heróis. O catálogo incluído funciona offline. Use **Update from Fabrary** para tentar a importação novamente mais tarde.

## Conectar um Tracker já instalado

1. Abra o Companion PC, conecte o Tracker com um cabo USB de dados e volte à tela inicial do dispositivo.
2. Se a porta não aparecer, clique em **Refresh Ports**. Selecione a porta do Tracker em **USB Port** e clique em **Read Tracker**.
3. Ao terminar, clique em **Disconnect** para encerrar a sessão com o Companion antes de voltar a jogar.

Após uma leitura bem-sucedida, a barra USB mostra o ID do Tracker, a versão do firmware e o status do microSD. Se a porta continuar desaparecendo, consulte [Solução de problemas](troubleshooting.md#a-porta-usb-fica-aparecendo-e-desaparecendo).

## Personalizar o Tracker

![Aba Customization com uma prévia de arte e o aviso de que o cartão microSD não pôde ser lido](../images/companion/customization.png)

### Trocar a arte de um herói

1. Use **Search heroes**, acima do catálogo, para buscar por nome, classe ou talento. Use o filtro **Image**, ao lado, para filtrar pela disponibilidade da arte.
2. Selecione um herói para conferir a arte instalada em **On Tracker**. O nome e o título do herói aparecem acima da prévia. Arraste o divisor para ampliar o espaço da prévia.
3. Clique em **Open Image…** e confira o recorte em **Upload Preview**. A prévia mostra a vida inicial e o texto do herói no layout do Tracker. O ícone **ⓘ** ao lado de **Open Image…** exibe as orientações sobre a arte e permite copiar um prompt de exemplo.
4. Use **Ctrl** ou **Shift** para selecionar vários heróis e clique em **Upload to 1 hero** ou no botão com a quantidade selecionada. Se o microSD estiver indisponível, insira um cartão em FAT32 e clique em **Read Tracker**. Se necessário, o primeiro envio cria as pastas de trabalho do Tracker em `/vdp`.

## Importar o histórico de partidas

1. Conecte o Tracker e abra **History**.
2. Acima da tabela **Matches**, clique em **Check for Matches**, ao lado de **Delete Selected**. Na mesma linha, **Import Matches** fica visível e é habilitado quando o Tracker encontra partidas salvas.
3. Clique em **Import Matches**. Escolha **No** para manter os originais no Tracker ou **Yes** para remover cada original após o Companion verificar e salvar a cópia. Escolha **Cancel** para sair antes de importar.
4. Confira o resultado acima da tabela. O Companion informa quantas partidas novas foram importadas ou exibe **No new matches imported.**. **Import Matches** fica desabilitado até você consultar as partidas novamente.

![Aba History após importar uma partida, com o resultado acima da tabela, Import Matches desabilitado e Life Log à direita](../images/companion/history.png)

### Consultar ou excluir partidas importadas

A tabela **Matches** mostra o placar final, o vencedor e o formato. Selecione uma linha para abrir o **Life Log** da partida. As alterações aparecem na ordem em que ocorreram, na coluna do participante afetado. Por exemplo, `−4 (40 → 36)` indica que o participante perdeu quatro pontos de vida e ficou com 36.

Para remover registros locais, marque as caixas **Select** correspondentes e clique em **Delete Selected** acima da tabela. Confira a mensagem de confirmação antes de excluir. Você pode consultar e excluir partidas importadas com o Tracker desconectado.

## Gerenciar o catálogo e o firmware

![Aba Maintenance com Device Settings, Hero Catalog, microSD Storage e Tracker Firmware](../images/companion/maintenance.png)

### Definir o nome de exibição

Em **Maintenance → Device Settings**, digite até dez caracteres ASCII em **Display Name** e clique em **Save Name**. Para voltar a usar **P1**, limpe o campo e salve. O nome fica no armazenamento interno e vale para novas partidas.

### Atualizar o catálogo de heróis

1. Clique em **Read Tracker** e abra **Maintenance → Hero Catalog**.
2. Compare as contagens de **Tracker** e **Fabrary** nos formatos compatíveis. O Companion consulta o Fabrary na primeira vez que você abre **Maintenance**. Clique em **Check Fabrary** para atualizar a contagem.
3. Clique em **Update from Fabrary** para baixar e instalar o catálogo. A operação requer acesso à internet e preserva as associações de artes e as cores de exibição dos heróis com IDs correspondentes. O catálogo fica no armazenamento interno, então a atualização funciona sem cartão microSD.

### Conferir o armazenamento do microSD

Conecte o Tracker via USB, clique em **Read Tracker** e abra **Maintenance → microSD Storage**. O painel exibe as seguintes informações.

- O resumo indica espaço usado, espaço livre e capacidade útil total. Por exemplo, `3.00 GiB used · 29.00 GiB free · 32.00 GiB total`.
- A **parte preenchida da barra** mostra o espaço ocupado. No exemplo, cerca de 9% do cartão está ocupado.
- **Scene images** conta cada imagem instalada uma única vez, mesmo quando vários heróis compartilham a mesma imagem.

O espaço livre e a contagem de imagens exigem o firmware **0.36.4** ou posterior. A capacidade total e a barra exigem a versão **0.36.5** ou posterior.

### Atualizar o firmware do Tracker

1. Volte à tela inicial do Tracker e selecione a porta USB dele. Se a versão instalada for igual à incluída no Companion, **Tracker Firmware** mostra **Up to date**, seguido da versão.
2. Clique em **Update Firmware** e confirme.
3. Mantenha o cabo USB conectado até o Tracker reiniciar e o Companion verificar a atualização. As atualizações de rotina via USB preservam o armazenamento interno do Tracker e os dados do microSD.

### Apagar a memória flash interna do Tracker

Clique em **Read Tracker** e selecione **Maintenance → Tracker Firmware → Erase Internal Flash**. Confira o ID do Tracker e a porta COM na janela de confirmação. Isso remove permanentemente o firmware, o histórico salvo no Tracker, o catálogo e as configurações internas. Os arquivos no microSD e as partidas já importadas para o computador são preservados. Use **Install Firmware** para configurar novamente a placa apagada.

## Consultar informações do projeto

Abra **About** para conhecer a história do Tracker e do Companion e consultar a versão instalada do Companion. **About Van Der Play** contém links da loja, do Instagram e de e-mail. **Support the Project** inclui a documentação e uma opção de doação via Pix quando disponível. Abra **Changelog** para consultar as notas incluídas no executável. As mesmas notas estão no [histórico de versões do projeto](changelog.md).

![Aba About com a descrição do produto, a versão do Companion e a seção de apoio ao projeto](../images/companion/about.png)

![Aba Changelog com a versão do Companion, a versão do firmware incluído e as notas da versão](../images/companion/changelog.png)

## Solução de problemas

Consulte [Solução de problemas do Tracker e do Companion](troubleshooting.md) para erros de inicialização, problemas com portas COM, o procedimento com **BOOT** e **RESET** e a preparação do microSD.
