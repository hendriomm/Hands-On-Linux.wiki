Para configurar o arquivo sysfs.c e utilizar os arquivos ldr e led:

Alterar a função attr_show

Teste: retornar o nome e "DevTitans" quando se acessar os arquivos led e ldr, respectivamente.

`static ssize_t attr_show(struct kobject *sys_obj, struct kobj_attribute *attr, char *buff) {`
    `// value representa o valor do led ou ldr`
    `int value = -1;`
    `// attr_name representa o nome do arquivo que está sendo lido (ldr ou led)`
    `const char *attr_name = attr->attr.name;`

    `// printk indicando qual arquivo está sendo lido`
    `printk(KERN_INFO "SmartLamp: Lendo %s ...\n", attr_name);`

    `// Implemente a leitura do valor do led usando a função usb_read_serial()`
        

    `//sprintf(buff, "%d\n", value);                   // Cria a mensagem com o valor do led, ldr`
    `if (strcmp(attr_name, "led") == 0) {`
        `sprintf(buff, "\n\nTIME 2 FTW!!!\n");`
    `}`
    `if (strcmp(attr_name, "ldr") == 0) {`
        `sprintf(buff, "\n\nDevTITANS\n");`
    `}`

    `return strlen(buff);`
`}`


Então, abrir um novo bash com usuário root através do comando:

`sudo bash`

Então, tentar acessar o arquivo: 
`cat /sys/kernel/smartlamp/led`
e
`cat /sys/kernel/smartlamp/ldr`

Veja o resultado a seguir:

![sysfs-inicio](https://github.com/hendriomm/Hands-On-Linux/assets/12205638/4fbd5e89-17da-47ba-bfb8-1384f5fb0aac)
