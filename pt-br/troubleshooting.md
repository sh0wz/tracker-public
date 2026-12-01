---
title: Solução de problemas do Tracker e do Companion
---
# Solução de problemas do Tracker e do Companion

Este guia se aplica ao Tracker com placa LCDWIKI ES3C28P e ao Companion PC para Windows. Para ver todas as etapas de configuração, consulte o [manual do Companion](companion-manual.md#instalar-o-firmware-em-uma-placa-nova).

## A porta USB fica aparecendo e desaparecendo

Na placa que testamos, o Windows adicionava e removia repetidamente a porta COM enquanto o log de inicialização do ESP32-S3 exibia `invalid header: 0xffffffff`. O processador tentava iniciar sem encontrar um cabeçalho válido na memória flash, o que pode ocorrer após apagar a memória interna. Esse comportamento da porta COM pode ter outras causas. Verifique o cabo e siga o procedimento de bootloader abaixo para estabelecer uma conexão estável. [Diagnóstico de modo de inicialização e cabeçalho da flash da Espressif](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html)

Em uma placa vazia ou com firmware de fábrica, vá direto para **Maintenance → Tracker Firmware → Install Firmware**. O instalador usa um protocolo diferente de **Read Tracker**. Se a porta cair antes de concluir a entrada automática no bootloader, entre manualmente.

## Entrar ou sair do bootloader com BOOT e RESET

Quando a porta COM estiver estável, tente **Install Firmware** com **Already in bootloader mode** desmarcado. Para entrar manualmente, siga estas etapas. [Guia de conexão serial da Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/establish-serial-connection.html)

1. Mantenha o cabo USB de dados conectado e segure **BOOT**.
2. Com **BOOT** pressionado, pressione e solte **RESET** uma vez. Depois solte **BOOT**. Se não conseguir acessar **RESET**, segure **BOOT** enquanto reconecta o USB e solte-o em seguida.
3. No Companion PC, clique em **Refresh Ports** e selecione a porta COM que aparecer. O número da porta pode mudar após a reinicialização.
4. Abra **Maintenance → Tracker Firmware → Install Firmware** e marque **Already in bootloader mode** antes de confirmar.
5. Após a gravação, se a tela continuar apagada no modo de bootloader e o Companion estiver aguardando a inicialização, pressione **RESET** uma vez com **BOOT** solto. Se necessário, desconecte e reconecte o USB com **BOOT** solto. [Orientações da Espressif para sair do modo de download](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/troubleshooting.html)

## A porta COM não aparece ou Read Tracker falha

- **A porta COM não aparece.** Teste um cabo USB de dados e uma porta USB direta do computador. Depois clique em **Refresh Ports**. No Gerenciador de Dispositivos do Windows, confira **Portas (COM e LPT)**. O Windows 10 e 11 incluem o driver serial USB para dispositivos compatíveis. Se aparecer um aviso de driver, consulte o Windows Update. [Driver serial USB da Microsoft](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-driver-installation-based-on-compatible-ids)
- **A porta USB parou de responder ou o Windows informou `ClearCommError`.** Feche monitores seriais e outras instâncias do Companion que possam estar usando a porta. Reconecte a placa, atualize a lista e selecione a porta novamente. Use **Install Firmware** para uma placa nova ou com firmware de fábrica. Para um Tracker já instalado, use **Read Tracker** quando ele chegar à tela inicial.
- **Um Tracker já instalado não responde.** Volte à tela inicial, solte **BOOT** e pressione **RESET** se o dispositivo ainda estiver no bootloader. Clique em **Read Tracker** novamente quando a tela inicial aparecer.
- **Um Tracker antigo não consegue atualizar via USB.** Entre em contato com o [suporte da Van Der Play](mailto:vanderplay0@gmail.com) e informe a versão instalada, se disponível, e a mensagem de erro do Companion.

## O firmware foi gravado, mas a instalação aguarda a tela inicial

Conclua a calibração da tela sensível ao toque se o Tracker exibir os alvos de calibração. Mantenha o USB conectado até o Companion terminar de verificar o firmware e o catálogo. Se o tempo de espera do Companion esgotar após o Tracker iniciar, volte à tela inicial e clique em **Read Tracker**.

Durante leituras ou gravações via USB, o firmware **0.36.6** e versões posteriores exibem **Connected / Please wait**. Se você abriu uma sessão com **Read Tracker**, clique em **Disconnect** ao terminar. Se a tela inicial continuar sem responder após o fim da operação, pressione **RESET** com **BOOT** solto. Em um Tracker com a versão **0.36.5**, use **Update Firmware** para instalar a versão **0.36.6** ou posterior, que tenta inicializar o toque novamente se a primeira tentativa falhar.

## O microSD está ausente, ilegível ou falha na configuração

Use um cartão microSD legível em **FAT32**. Um microSDHC de até **32 GB** é a opção mais simples. Cartões SDXC maiores costumam vir formatados em exFAT, e a compatibilidade com cartões de maior capacidade ainda precisa ser confirmada no Tracker. [Visão geral de capacidade e formatos da SD Association](https://www.sdcard.org/developers/sd-standard-overview/capacity-sd-sdhc-sdxc-sduc/)

- **Durante Install Firmware.** Encaixe ou reinsira o cartão e clique em **Retry** em **Set Up microSD**. Se precisar formatá-lo, faça uma cópia dos arquivos, formate-o em FAT32 no computador e tente novamente. **Cancel** pula a configuração do cartão e permite concluir as demais etapas da instalação.
- **Após a instalação.** Insira o cartão e clique em **Read Tracker**. A mensagem **Image library is empty** indica que o cartão foi montado e pode receber artes. O primeiro envio cria as pastas de trabalho do Tracker em `/vdp`.
- **As artes continuam indisponíveis.** Verifique o cartão e leia o Tracker novamente. Se houver um arquivo no caminho em que o Tracker precisa criar uma pasta, faça uma cópia e mova-o. Assim que o cartão puder ser lido, tente enviar a arte novamente.

O catálogo base, **Update from Fabrary** e **Save Name** usam o armazenamento interno. Você pode usá-los mesmo quando o cartão microSD estiver indisponível.

## O Fabrary está indisponível

O catálogo incluído fica disponível após a instalação offline. Quando houver conexão com a internet, use **Maintenance → Hero Catalog → Check Fabrary** para atualizar a contagem ou **Update from Fabrary** para instalar o catálogo mais recente disponível.
