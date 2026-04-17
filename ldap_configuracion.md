Configuración LDAP

1. LDAP (Lightweight Directory Access Protocol) es un protocolo que 
permite acceder y mantener servicios de directorio. 
Se utiliza para centralizar la gestión de usuarios, grupos y recursos 
dentro de una organización, facilitando la autenticación y autorización.

2. La arquitectura de danse.local incluye el dominio de raiz y el admin
por medio de un archivo ldif, las unidades de organizacion como IT, soporte
y finanzas, los grupos de developers, support hy finanzas y por ultimo,
los usuarios de1, dev2, sup1 y fin1.

3. sudo apt install slapd ldap-utils libnss-ldapd libpam-ldapd nscd -y
sudo ldapadd -Y EXTERNAL -H ldapi:/// -f raiz.ldif
ldapadd -x -D "cn=admin,dc=empresa,dc=local" -W -f ous.ldif
ldapadd -x -D "cn=admin,dc=empresa,dc=local" -W -f groups.ldif
ldapadd -x -D "cn=admin,dc=empresa,dc=local" -W -f users.ldif
ldapsearch -x -D "cn=admin,dc=empresa,dc=local" -W -b "dc=empresa,dc=local"

4. 
Estructura

OU IT

Grupo: developers (gidNumber: 1001)

Usuarios: dev1, dev2

OU Soporte

Grupo: support (gidNumber: 1002)

Usuario: sup1

OU Finanzas

Grupo: finanzas (gidNumber: 1003)

Usuario: fin1

Cada usuario tiene:

uidNumber único (2001, 2002, 2003, 2004)

homeDirectory en /home/<uid>

loginShell /bin/bash

userPassword

5. 
- ![1](imagenes/capturas/1.jpeg)
- ![2](imagenes/capturas/2.jpeg)
- ![3](imagenes/capturas/3.jpeg)
- ![4](imagenes/capturas/4.jpeg)
- ![5](imagenes/capturas/5.jpeg)
- ![6](imagenes/capturas/6.jpeg)
- ![7](imagenes/capturas/7.jpeg)
- ![8](imagenes/capturas/8.jpeg)
- ![9](imagenes/capturas/9.jpeg)
- ![10](imagenes/capturas/10.jpeg)
- ![11](imagenes/capturas/11.jpeg)
- ![12](imagenes/capturas/12.jpeg)
- ![13](imagenes/capturas/13.jpeg)
- ![14](imagenes/capturas/14.jpeg)
- ![15](imagenes/capturas/15.jpeg)
- ![16](imagenes/capturas/16.jpeg)
- ![17](imagenes/capturas/17.jpeg)
- ![18](imagenes/capturas/18.jpeg)
- ![19](imagenes/capturas/19.jpeg)
- ![20](imagenes/capturas/20.jpeg)
