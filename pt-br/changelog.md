---
title: Histórico de versões
---
# Histórico de versões

## Companion PC 0.11.0

Inclui o firmware **0.36.6** do Tracker.

### Adições

- A aba **About** ganhou o botão **Support on Buy Me a Coffee** para doações ao projeto Tracker.

### Alterações

- Os links da aba **About** viraram botões com ícones para Shopee, Instagram, e-mail e documentação.
- Os botões em **About Van Der Play** e **Support the Project** ficam lado a lado quando há espaço. Em janelas mais estreitas, ficam empilhados à esquerda.
- O Companion abre maximizado para dar mais espaço aos controles de **Maintenance** e aos botões de **About**.

## Companion PC 0.10.0

Inclui o firmware **0.36.6** do Tracker.

### Adições

- Primeira instalação de firmware offline para a LCDWIKI ES3C28P, com entrada automática no bootloader e opção manual. O Companion detecta se o firmware do Tracker já está instalado e pede confirmação antes de substituir o firmware de fábrica.
- Preparação das pastas do microSD durante a instalação, com opção de tentar de novo ou pular a etapa, e importação opcional do catálogo do Fabrary após a inicialização do Tracker.
- Opção **Erase Internal Flash** em **Tracker Firmware**, com confirmação e verificação da identidade do dispositivo.
- Notas deste histórico na aba **Changelog** do Companion.

### Alterações

- A configuração do nome de exibição passou para **Maintenance → Device Settings**, e a aba **About** ganhou um link de contato por e-mail.
- A barra de status USB ficou mais compacta, os resumos de firmware e microSD ficaram mais claros, e a prévia da arte passou a exibir o nome e o título do herói no mesmo layout do Tracker.
- **Import Matches** fica sempre visível. O botão é habilitado após uma verificação bem-sucedida e volta a ser desabilitado após a importação. O resultado informa quantas partidas novas foram importadas.

### Correções

- **Read Tracker** interrompe a operação após um erro de USB e mostra como reconectar o dispositivo ou instalar o firmware em uma placa nova.
- O instalador de firmware permanece centralizado sobre a janela do Companion. Os ícones de ajuda abrem acima dos botões de ação.
- O Tracker indica atividade USB durante a configuração inicial e tenta inicializar a tela sensível ao toque novamente se a primeira tentativa falhar.
