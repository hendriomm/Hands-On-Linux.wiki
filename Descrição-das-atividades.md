# Esquema de montagem
Antes de começar a fazer o circuito final, decidimos testar os componentes para verificar se estavam funcionando normalmente.
O primeiro a ser testado foi o LED, que primeiro conectamos com o resistor fornecido (que era de 10k). Tentamos primeiramente usar a saída analógica da ESP para verificarmos se conseguíamos usar a saída para regular a luminosidade do LED. 

O nosso primeiro teste não deu certo por conta de problemas de pinagem, Então testamos o LED com uma saída digital para verificar se ele estava funcionando normalmente. Esse segundo teste deu certo, porém o LED estava muito fraco. Pensamos que poderia ser problema no LED. Após um tempo , com a ajuda do monitor Mateus, descobrimos que era por conta do resistor que possuía uma resistência muito alta. Após isso, mudamos o circuito tirando o resistor (por conta de não ter um disponível com uma resistência mais baixa) e o LED aparentava ligar e desligar normalmente. Finalizamos testando a saída analógica que conseguia ligar e desligar o LED de maneira gradual. 

Depois, testamos o LDR, que inicialmente foi ligado com um pino no positivo e outro diretamente na porta de entrada da ESP. Quando testamos essa ligação, o LDR apresentava um valor que parecia fixo, não mudando nunca. O que nos deixou confusos por conta dele não estar funcionando. Depois descobrimos que ele estava funcionando sim, porém estava muito sensível. O monitor Mateus nos auxiliou dizendo que a montagem estava incorreta.

Remontamos, mantendo o positivo na entrada no LDR, porém, com uma saída do LDR no resistor de 10k ligado no terra, e outra saída na ESP. Essa nova ligação fez com que tivéssemos os valores corretos saindo no monitor serial. 

Depois de testados os componentes, precisávamos só montar o circuito novamente. Montamos com o LED indo no pino 25, e o LDR no pino 36. Uma vez montado, precisávamos fazer o código


Foto do esp32

# Programação do Firmware 

....

# Entrada e Saída dos Comandos

....

# Dúvidas Encontradas e Soluções da Atividade 

....

# Participantes Envolvidos 

- Matheus Silva dos Santos 
- Ricardo Augusto Silva Bonfim