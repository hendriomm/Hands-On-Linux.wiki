# Leitura

Para rodar o driver de forma mais prática, implementamos um pequeno script que remove todos os drivers que o ESP32 normalmente usaria e instala o nosso driver.

O script é este:

```bash
sudo rmmod serial
sudo rmmod usbserial
sudo rmmod sysfs
sudo rmmod cp210x
make
sudo rmmod serial.ko
sudo insmod serial.ko
lsmod | grep serial
```


Nossa maior dificuldade com esta tarefa foi conseguir processar a mensagem sendo lida do serial. Inicialmente, tentamos processar como se fosse uma string terminada em '\0', o que falhou. Depois tentamos buscar pelo '\n' ao fim da mensagem, mas descobrimos que a leitura do serial não estava recebendo a mensagem toda de uma vez, e sim apenas alguns caracteres por leitura. Isso foi resolvido criando um segundo buffer que recebia as strings acumuladas do buffer de leitura do serial. Depois de conseguir ler a string de fato, usamos uma função que buscava a mensagem de incialização do dispositivo e extraía o valor do LDR.

Alunos responsáveis:
Hendrio Medeiros Marques, Raquel Folz Cavalcante, Wadrian Araujo de Moura, Giulia Lima Duarte

# Escrita

Nessa parte da atividade, utilizamos a funcão `usb_bulk_msg` para enviar uma mensagem para o Esp32. 
```C
static int usb_write_serial(char *cmd, int param) {
    .
    .
    sprintf(usb_out_buffer, "%s %d\n", cmd, param);
    printk(KERN_INFO "SmartLamp: Enviando comando %s", usb_out_buffer);
    ret = usb_bulk_msg(smartlamp_device, usb_sndbulkpipe(smartlamp_device, usb_out), usb_out_buffer, strlen(usb_out_buffer), &actual_size, 1000*HZ);
    if (ret) {
            printk(KERN_ERR "SmartLamp: Erro de codigo %d ao enviar comando!\n", ret);
            return -1;
    }
    .
    .
}
```
Utilizamos `sprintf` para "colocar" nossa mensagem no buffer de saída. Incluindo o parametro enviado para a funcão. 
Depois, printamos o comando enviado para fins de debug. 
E após isso, é enviada a mensagem. Com o seguinte resultado no esp:

<img src="https://i.ibb.co/1bCfygT/IMG-2385.jpg" width="400" >

Não encontramos dificuldades em relacao ao que precisava ser feito nessa atividade, mas, como achávamos que nessa fase também precisava ler o resultado mandando pelo Esp, tivemos dificuldades em relacão à isso. Somente após esclarecimentos sobre a atividade, vimos que só precisávamos escrever nessa etapa!

## Alunos Responsáveis:
- Matheus Silva dos Santos 
- Ricardo Augusto Silva Bonfim
