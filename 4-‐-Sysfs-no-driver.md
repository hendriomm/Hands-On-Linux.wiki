Para configurar o arquivo sysfs.c e utilizar os arquivos ldr e led:

Alterar a função attr_show

Teste: retornar o nome e "DevTitans" quando se acessar os arquivos led e ldr, respectivamente.

```c
static ssize_t attr_show(struct kobject *sys_obj, struct kobj_attribute *attr, char *buff) {
    // value representa o valor do led ou ldr
    int value = -1;
    // attr_name representa o nome do arquivo que está sendo lido (ldr ou led)
    const char *attr_name = attr->attr.name;

    // printk indicando qual arquivo está sendo lido
    printk(KERN_INFO "SmartLamp: Lendo %s ...\n", attr_name);

    // Implemente a leitura do valor do led usando a função usb_read_serial()
        

    //sprintf(buff, "%d\n", value);                   // Cria a mensagem com o valor do led, ldr
    if (strcmp(attr_name, "led") == 0) {
        sprintf(buff, "\n\nTIME 2 FTW!!!\n");
    }
    if (strcmp(attr_name, "ldr") == 0) {
        sprintf(buff, "\n\nDevTITANS\n");
    }

    return strlen(buff);
}
```
Utilizando nosso script, instalamos o driver rodando
`./install_driver_serialw.sh sysfs`


Precisa-se, então, abrir um novo bash com usuário root através do comando:

`sudo bash`

Por fim, tentar acessar o arquivo: 
`cat /sys/kernel/smartlamp/led`
e
`cat /sys/kernel/smartlamp/ldr`

Veja o resultado a seguir:

![sysfs-inicio](https://github.com/hendriomm/Hands-On-Linux/assets/12205638/4fbd5e89-17da-47ba-bfb8-1384f5fb0aac)

Alterando a função attr_store:

Alteramos a função de forma que ela ficou desse jeito: 


```c
static ssize_t attr_store(struct kobject *sys_obj, struct kobj_attribute *attr, const char *buff, size_t count) {
    long ret, value;
    const char *attr_name = attr->attr.name;
    
    if (strcmp(attr_name, "ldr") == 0) {
    	printk(KERN_ALERT "Erro! Acesso ao arquivo não permitido\n");
    	return -EACCES;
    }

    // Converte o valor recebido para long
    ret = kstrtol(buff, 10, &value);
    if (ret) {
        printk(KERN_ALERT "SmartLamp: valor de %s invalido.\n", attr_name);
        return -EACCES;
    }

    printk(KERN_INFO "SmartLamp: Setando %s para %ld ...\n", attr_name, value);

    if (ret < 0) {
        printk(KERN_ALERT "SmartLamp: erro ao setar o valor do %s.\n", attr_name);
        return -EACCES;
    }
    
    if (strcmp(attr_name, "led") == 0) {
    	printk(KERN_ALERT "Valor atual do led: %ld\n", value);
    	return strlen(buff);;
    }

    return strlen(buff);


}
```

Utilizando o terminal já aberto (em root), usando o comando ``echo 1 > /sys/kernel/smartlamp/led`` e ``echo 1 > /sys/kernel/smartlamp/ldr``, obtemos:


![sysfs-store](https://github.com/hendriomm/Hands-On-Linux/assets/12205638/38bc8fb0-5fcd-4946-af18-8950988997db)

Descreva os atributos da struct kobj_attribute
static struct kobj_attribute  led_attribute = __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);

As funções show e store são usadas para simular o acesso de leitura e es
Liste os seus 4 atributos e explique as suas funções
Enumere os alunos responsáveis por essa task