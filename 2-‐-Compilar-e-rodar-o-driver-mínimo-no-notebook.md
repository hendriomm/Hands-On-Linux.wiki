Descarregar o driver padrão do ESP32:
1 - Foi utilizado o comando rmmod esp32 para descarregar o driver padrão do ESP32 do sistema.


Encontrar os IDs do SmartLamp:
2 - Para encontrar os IDs do SmartLamp, foi executado o comando lsusb no terminal e que permitiu identificar os IDs vendor e product associados ao dispositivo.

Alunos responsáveis e contribuições:
Responsáveis: Wadrian e hendrio

Contribuições:
Hendrio: Escreveu o código inicial do probe.c.
Hendrio: Fez as modificações necessárias no Makefile para compilar o probe.c.
Wadrian: Testou a carga do driver e verificou a mensagem no dmesg.
