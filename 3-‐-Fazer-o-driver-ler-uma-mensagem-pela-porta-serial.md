Nossa maior dificuldade com esta tarefa foi conseguir processar a mensagem sendo lida do serial. Inicialmente, tentamos processar como se fosse uma string terminada em '\0', o que falhou. Depois tentamos buscar pelo '\n' ao fim da mensagem, mas descobrimos que a leitura do serial não estava recebendo a mensagem toda de uma vez, e sim apenas alguns caracteres por leitura. Isso foi resolvido criando um segundo buffer que recebia as strings acumuladas do buffer de leitura do serial. Depois de conseguir ler a string de fato, usamos uma função que buscava a mensagem de incialização do dispositivo e extraía o valor do LDR.

Alunos responsáveis:
Hendrio Medeiros Marques
Raquel Folz Cavalcante
Wadrian Araujo de Moura
Giulia Lima Duarte