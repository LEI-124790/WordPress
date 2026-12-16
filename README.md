# WordPress local

Stack local de WordPress, MySQL e phpMyAdmin.

## Endereços

- WordPress: http://localhost/ (porta 80)
- Administração: http://localhost/wp-admin/
- phpMyAdmin: http://localhost:8081/

## Arranque

1. Copie `.env.example` para `.env` e substitua os valores de exemplo por passwords fortes e únicas:

   ```sh
   cp .env.example .env
   ```

2. Inicie os serviços:

   ```sh
   docker compose up -d
   ```

As portas estão limitadas a `127.0.0.1`. Se já houver outro serviço a usar a porta 80 ou 8081, pare essa stack ou altere o mapeamento de portas neste ficheiro.

## Cópia de segurança

O `db/backup.sql` incluído é uma cópia sanitizada para publicação: os endereços de email e números de telefone foram removidos, as passwords das contas WordPress foram inutilizadas e os tokens de sessão foram eliminados.

Para criar um dump completo a partir da stack em execução, guarde-o localmente:

```sh
docker exec docker-wordpress-db-1 sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --set-gtid-purged=OFF wordpress' > db/backup.local-private.sql
```

O dump completo pode conter dados pessoais e hashes de passwords. `db/backup.local-private.sql` está excluído do Git; reveja e sanitize qualquer cópia antes de a partilhar.

Para copiar os temas, plugins e uploads do contentor WordPress:

```sh
docker cp docker-wordpress-wordpress-1:/var/www/html/wp-content ./wp-content
```

## Credenciais e privacidade

As credenciais do administrador do WordPress não são guardadas neste README. Guarde-as num gestor de passwords e não as adicione ao Git.

`.env` e os uploads estão excluídos do Git para evitar publicar credenciais e ficheiros pessoais sem revisão.
