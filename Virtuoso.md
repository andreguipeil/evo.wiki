### Comandos para importar os RDF's

Entra como root

`$ sudo su`

cria a pasta

`$ mkdir /tmp/rdf-computacao-ufpel`

Joga os rdf's pra o tmp para ter acesso

`$ cp /home/agpeil/projetos/SLattes-master/rdf-computacao-ufpel/* /tmp/rdf-computacao-ufpel/`

`$ chmod 777 /tmp/rdf-computacao-ufpel/*`

Acessa o isql

`$ /usr/bin/isql-vt 1111 seuLogin suaSenha`

`$ ld_dir_all('/tmp/rdf-computacao-ufpel', '*.rdf' ,'http://laropa.com.br');`

`$ rdf_loader_run ();`