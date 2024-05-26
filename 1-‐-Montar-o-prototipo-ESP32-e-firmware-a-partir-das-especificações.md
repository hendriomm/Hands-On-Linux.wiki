# Esquema de montagem
Antes de começar a fazer o circuito final, decidimos testar os componentes para verificar se estavam funcionando normalmente.
O primeiro a ser testado foi o LED, que primeiro conectamos com o resistor fornecido (que era de 10k). Tentamos primeiramente usar a saída analógica da ESP para verificarmos se conseguíamos usar a saída para regular a luminosidade do LED. 

O nosso primeiro teste não deu certo por conta de problemas de pinagem, Então testamos o LED com uma saída digital para verificar se ele estava funcionando normalmente. Esse segundo teste deu certo, porém o LED estava muito fraco. Pensamos que poderia ser problema no LED. Após um tempo , com a ajuda do monitor Mateus, descobrimos que era por conta do resistor que possuía uma resistência muito alta. Após isso, mudamos o circuito tirando o resistor (por conta de não ter um disponível com uma resistência mais baixa) e o LED aparentava ligar e desligar normalmente. Finalizamos testando a saída analógica que conseguia ligar e desligar o LED de maneira gradual. 

Depois, testamos o LDR, que inicialmente foi ligado com um pino no positivo e outro diretamente na porta de entrada da ESP. Quando testamos essa ligação, o LDR apresentava um valor que parecia fixo, não mudando nunca. O que nos deixou confusos por conta dele não estar funcionando. Depois descobrimos que ele estava funcionando sim, porém estava muito sensível. O monitor Mateus nos auxiliou dizendo que a montagem estava incorreta.

Remontamos, mantendo o positivo na entrada no LDR, porém, com uma saída do LDR no resistor de 10k ligado no terra, e outra saída na ESP. Essa nova ligação fez com que tivéssemos os valores corretos saindo no monitor serial. 

Depois de testados os componentes, precisávamos só montar o circuito novamente. Montamos com o LED indo no pino 25, e o LDR no pino 36. Uma vez montado, precisávamos fazer o código

<img src="https://i.ibb.co/g31JB66/esp32.jpg" width="400" >

# Programação do Firmware 

No primeiro dia da atividade do Hands On, após a montagem de alguns componentes, começamos a programar o firmware com alguns comandos básicos iniciais, como acender o led, apagar o led, ler o valor do LDR, etc.

Foi uma etapa incial bastante essencial, pois foi bom para relembrar alguns conceitos com a parte de embarcados, como a programação de um microcontrolador, a utilização de sensores, etc. Isso porque para mim (Matheus Silva), nunca tinha utilizado um esp32 antes, somente um arduino. Tive no inicío um pouco de dificuldade em relação à pinagem do esp32.

Ao fim do primerio dia, conseguimos programar o firmware com alguns dos comandos básicos, de reconhecimento do esquema de montagem. 

Eu (Matheus Silva) decidi levar o esp32 para casa para continuar a programação do firmware. Confesso que a pior parte foi a parte de selecionar o driver da placa corretamente. Depois de muitas tentativas, consegui selecionar o driver correto  (ESP32 Dev Module). 

Após isso, apareceu outro problema, relacionado com o não reconhecimento da porta com o esp32, dizia que não existia. Consegui resolver esse problema com a ajuda do seguinte link: <a> https://stackoverflow.com/questions/73923341/unable-to-flash-esp32-the-port-doesnt-exist</a>.

A solução era alterar as permissões do usuário, com os seguintes comando no terminal:

```
$ sudo adduser <username> dialout
$ sudo chmod a+rw /dev/ttyUSB0
```

Após resolver esses dois problemas, eu consegui finalmente programar o firmware com sucesso.

# Entrada e Saída dos Comandos

Para a entrada e saída dos comandos, utilizamos a comunicação serial. Após o upload do firmware para o ESP32, abrimos o monitor serial do Arduino IDE para enviar os seguintes comandos: 

## Entradas

- `SET_LED X`: X representa a intensidade de luminosidade do led entre 0 e 100. Caso o usuário envie um valor fora desse intervalo, o firmware irá ignorar o comando.

- `GET_LED`: Retorna o valor da intensidade de luminosidade do led, no valor normalizado entre 0 e 100.

- `GET_LDR`: Retorna o valor da luminosidade capturada pelo sensor LDR, no valor normalizado entre 0 e 100.

## Saídas

- `RES SET_LED 1`: Quando o valor inserido após o uso do comando `SET_LED` estiver no intervalo 0 a 100.

- `RES SET_LED -1`: Qualquer entrada inválida do comando `SET_LED`.

- `RES GET_LED Y`: Resposta para o comando `GET_LED` onde Y é o valor atual do led, no intervalo 0 a 100.

- `RES GET_LDR Z`: Resposta para o comando `GET_LDR` onde Z é o valor atual do ldr, no intervalo 0 a 100.

- `ERR Unknown command.`: Resposta para qualquer comando inválido.

# Dúvidas Encontradas e Soluções da Atividade 

Uma das dúvidas encontradas durante a execução da atividade foi em relação ao LDR. Isso porque o valor que estava sendo retornado pelo LDR era valores incomuns. Então chamamos o monitor Mateus Preste, no qual analisou o esquema de montagem e percebeu que faltava um resistor de 10k para o LDR. Após a adição do resistor, o LDR passou a funcionar normalmente.

Outra dúvida foi em relação à variável ```int ldrMax = 4000``` que estava no código base do firmware. Lendo a especificação, não falava que tinha que normalizar o valor do LDR também, somente o valor do LED. Com isso, eu (Matheus Silva) mandei uma mensagem para o monitor Mateus Preste perguntando sobre a utilização dessa variável. 

Ele me respondeu que o valor do LDR também deveria ser normalizado utilizando a variável ```ldrMax``` e que realmente estava faltando essa informação na especificação da atividade.

Tirando essas duas dúvidas, o restante da atividade foi bem tranquila e bastante divertida.

# Participantes Envolvidos 

- Matheus Silva dos Santos 
- Ricardo Augusto Silva Bonfim