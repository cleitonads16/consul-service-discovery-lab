# Consul Service Discovery Lab

Laboratório para estudar descoberta de serviços com HashiCorp Consul, agentes server e client, health checks, UI e criptografia Gossip em containers Docker.

> Este projeto é educacional. Ele usa endereços IP configurados manualmente e algumas configurações são temporárias. Leia as limitações antes de usá-lo fora do laboratório.

## Arquitetura do laboratório

- **3 servers Consul**: mantêm o catálogo e o estado do cluster usando Raft.
- **2 clients Consul**: representam nós que registram serviços no catálogo.
- **Nginx no consulclient01**: responde `Hello` na porta `8080`; o client01 tem um health check HTTP.
- **UI/API Consul**: publicada pelo `consulserver01` somente em `127.0.0.1:8500`.
- **Gossip Encryption**: a chave é mantida localmente em `.env`, ignorado pelo Git.

Os arquivos de configuração dos agentes ficam em [`servers/`](./servers) e [`clients/`](./clients). O Compose cria os containers, mas inicia `tail -f /dev/null`, não os agentes Consul. Os agentes são iniciados manualmente com os comandos abaixo.

## Pré-requisitos

- Docker Engine e Docker Compose.
- WSL 2 com Docker acessível, caso esteja usando Windows.
- O repositório clonado localmente.

## Preparar a chave Gossip

Não publique a chave real. Em um clone novo:

1. Copie `.env.example` para `.env`.
2. Gere uma chave com:

   ```sh
   docker run --rm consul:1.10 consul keygen
   ```

3. Coloque o resultado no campo `CONSUL_GOSSIP_KEY` do arquivo `.env` e restrinja as permissões:

   ```sh
   chmod 600 .env
   ```

O `.env` não é lido automaticamente pelo Compose neste projeto. Carregue-o no shell WSL antes de iniciar os agentes:

```sh
set -a
. ./.env
set +a
```

Todos os agentes do mesmo cluster precisam receber a mesma chave. Os comandos abaixo criam um arquivo de configuração temporário com permissão restrita, removem a variável do ambiente do processo e carregam esse arquivo com `-config-file`. Não coloque a chave nos JSONs versionados, no Compose, em logs ou neste README.

## Iniciar o laboratório

Crie os containers:

```sh
docker compose up -d
```

O Compose mantém os containers disponíveis, mas não inicia os agentes. Antes de iniciar os agentes, confira os IPs atribuídos:

```sh
for c in consulserver01 consulserver02 consulserver03 consulclient01 consulclient02; do
  printf '%s: ' "$c"
  docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' "$c"
done
```

Os JSONs e comandos abaixo usam os IPs atuais do laboratório (`server01=.4`, `server02=.5`, `server03=.2`, `client01=.3`, `client02=.6`). Se os IPs forem diferentes, atualize `bind_addr`, `retry_join` e os comandos dos clients antes de iniciar.

Inicie os três servers:

```sh
docker exec -d -e CONSUL_GOSSIP_KEY="$CONSUL_GOSSIP_KEY" consulserver01 \
  sh -c 'umask 077; printf "{\"encrypt\":\"%s\"}\n" "$CONSUL_GOSSIP_KEY" > /tmp/consul-encrypt.json; unset CONSUL_GOSSIP_KEY; exec consul agent -config-dir=/etc/consul.d -config-file=/tmp/consul-encrypt.json'
docker exec -d -e CONSUL_GOSSIP_KEY="$CONSUL_GOSSIP_KEY" consulserver02 \
  sh -c 'umask 077; printf "{\"encrypt\":\"%s\"}\n" "$CONSUL_GOSSIP_KEY" > /tmp/consul-encrypt.json; unset CONSUL_GOSSIP_KEY; exec consul agent -config-dir=/etc/consul.d -config-file=/tmp/consul-encrypt.json'
docker exec -d -e CONSUL_GOSSIP_KEY="$CONSUL_GOSSIP_KEY" consulserver03 \
  sh -c 'umask 077; printf "{\"encrypt\":\"%s\"}\n" "$CONSUL_GOSSIP_KEY" > /tmp/consul-encrypt.json; unset CONSUL_GOSSIP_KEY; exec consul agent -config-dir=/etc/consul.d -config-file=/tmp/consul-encrypt.json'
```

Depois, inicie os clients:

```sh
docker exec -d -e CONSUL_GOSSIP_KEY="$CONSUL_GOSSIP_KEY" consulclient01 \
  sh -c 'umask 077; printf "{\"encrypt\":\"%s\"}\n" "$CONSUL_GOSSIP_KEY" > /tmp/consul-encrypt.json; unset CONSUL_GOSSIP_KEY; exec consul agent -bind=172.20.0.3 -config-dir=/etc/consul.d -config-file=/tmp/consul-encrypt.json -retry-join=172.20.0.4 -retry-join=172.20.0.5'
docker exec -d -e CONSUL_GOSSIP_KEY="$CONSUL_GOSSIP_KEY" consulclient02 \
  sh -c 'umask 077; printf "{\"encrypt\":\"%s\"}\n" "$CONSUL_GOSSIP_KEY" > /tmp/consul-encrypt.json; unset CONSUL_GOSSIP_KEY; exec consul agent -bind=172.20.0.6 -config-dir=/etc/consul.d -config-file=/tmp/consul-encrypt.json -retry-join=172.20.0.4 -retry-join=172.20.0.5 -retry-join=172.20.0.2'
```

Esses comandos pressupõem que os containers foram criados pelo Compose e que `.env` já foi carregado no shell. Não os execute para iniciar uma segunda instância se o agente já estiver rodando: isso causa conflito nas portas Consul.

## Nginx e registro do serviço

O Compose usa a imagem `consul:1.10`; a instalação do Nginx feita durante o laboratório está apenas no container em execução e não é reproduzida por um clone novo. Para recriar o exemplo no client01:

```sh
docker exec consulclient01 apk add --no-cache nginx
docker exec -i consulclient01 sh -c 'cat > /etc/nginx/http.d/default.conf' <<'NGINX'
server {
    listen 8080 default_server;
    listen [::]:8080 default_server;

    location / {
        default_type text/plain;
        return 200 "Hello";
    }
}
NGINX
docker exec consulclient01 nginx -t
docker exec consulclient01 nginx
```

O arquivo `clients/consul01/services.json` registra o serviço `nginx` na porta `8080` e verifica `http://localhost:8080/`. Esse `localhost` é o próprio container client01, não o WSL host.

## Verificar o cluster e o serviço

```sh
docker exec consulserver02 consul members
docker exec consulserver02 consul operator raft list-peers
docker exec consulclient01 consul catalog services
docker exec consulclient01 curl -i http://localhost:8080/
```

O client01 deve retornar HTTP `200` com `Hello`. Para consultar instâncias saudáveis pela API:

```sh
curl 'http://localhost:8500/v1/health/service/nginx?passing=true'
```

## Acessar a UI

Abra **[http://localhost:8500/ui/](http://localhost:8500/ui/)** no navegador do host. A publicação está limitada a `127.0.0.1` para não expor a UI na rede local.

## Segurança e limitações

- `encrypt` protege o tráfego Gossip; não habilita TLS para a API HTTP nem ACLs.
- O laboratório está com ACLs desabilitadas. A UI/API local não deve ser exposta publicamente.
- Os IPs são fixados nos JSONs, mas o Compose não fixa os endereços da rede. Após recriar os containers, confira e ajuste os IPs.
- Apenas o server01 usa o volume local `servers/server01-data`; os servers 02 e 03 usam `/tmp` como `data_dir`. O estado destes últimos pode ser perdido ao recriar seus containers.
- O Nginx instalado manualmente e sua configuração também não sobrevivem à recriação do client01.
- Para produção, use armazenamento persistente para todos os servers, descoberta de membros apropriada ao ambiente, ACLs, TLS, gestão de segredos e monitoramento.

## Documentação

Consulte a [documentação oficial do Consul](https://developer.hashicorp.com/consul/docs).
