

## 🧠 VISÃO GERAL

- Este repositório-documento é um mapa de sobrevivência para operar os componentes centrais do ecossistema:

- **n8n** -> motor das automações
- **Baileys API** -> ponte com o WhatsApp
- **Nginx** -> sentinela do tráfego
- **systemd** -> invocador de serviços persistentes
- **Postgres** -> cofre de dados
- **SSH** -> cordão umbilical com a máquina remota

Aqui não há clique colorido de painel corporativo.  
Aqui há comandos.  
Ferro, terminal e intenção.

# 🔥 MONITORAMENTO DO N8N

Acompanhar os serviços principais do n8n em tempo real:

```bash
journalctl -u n8n-main -u n8n-worker -f
```

Iniciar o serviço principal do n8n:

```bash
systemctl start n8n-main
```

---

# ⚙️ EDIÇÃO DOS SERVIÇOS SYSTEMD

Arquivos de serviço do worker e do processo principal do n8n:

```bash
vim /etc/systemd/system/n8n-worker.service
vim /etc/systemd/system/n8n-main.service
```

Depois de qualquer alteração em arquivos de serviço, recarregue o systemd:

```bash
systemctl daemon-reload
```

> Quando você altera a engrenagem invisível, precisa avisar o daemon.  
> Caso contrário, ele continua adorando o passado.

---

# 🌐 CONFIGURAÇÃO DO NGINX

Editar a configuração do site do n8n:

```bash
vim /etc/nginx/sites-available/n8n
```

Criar link simbólico para habilitar um site no nginx:

```bash
sudo ln -s /etc/nginx/sites-available/plano /etc/nginx/sites-enabled/plano
```

> No nginx, `sites-available` é o arsenal.  
> `sites-enabled` é o front de batalha.

---

# 🐘 ACESSO AO POSTGRES

Entrar no console do PostgreSQL como usuário postgres:

```bash
sudo -u postgres psql
```

---

# 🛰️ SSH PERSISTENTE

Conexão SSH com keepalive para reduzir quedas por ociosidade:

```bash
ssh -o ServerAliveInterval=30 -o ServerAliveCountMax=6 USUARIO@IP
```

### O que isso faz

- envia um sinal a cada **30 segundos**
- tolera até **6 falhas**
- ajuda a manter a conexão viva em redes temperamentais

Porque a internet, às vezes, age como um pombo-correio embriagado.

---

# 📡 MONITORAMENTO DA BAILEYS API

Acompanhar logs da API em tempo real:

```bash
journalctl -u baileys-api -f
```

---

# 🛠️ CONTROLE DE PERMISSÕES

Dar posse de um diretório para o usuário `bragaus`:

```bash
sudo chown -R bragaus:bragaus /caminho/do/diretorio
```

Conceder permissão total de leitura, escrita e execução para o dono:

```bash
sudo chmod -R u+rwx /caminho/do/diretorio
```

## Quando usar

Use isso quando um diretório precisar ser manipulado por um usuário comum com privilégios operacionais naquele caminho específico.

> Permissão errada é uma das formas mais antigas de feitiçaria mal executada no Linux.

---

# 🧷 RESUMO OPERACIONAL

## Logs ao vivo

```bash
journalctl -u n8n-main -u n8n-worker -f
journalctl -u baileys-api -f
```

## Inicialização e recarga

```bash
systemctl start n8n-main
systemctl daemon-reload
```

## Edição de arquivos críticos

```bash
vim /etc/systemd/system/n8n-worker.service
vim /etc/systemd/system/n8n-main.service
vim /etc/nginx/sites-available/n8n
```

## Habilitar site no nginx

```bash
sudo ln -s /etc/nginx/sites-available/plano /etc/nginx/sites-enabled/plano
```

## Banco de dados

```bash
sudo -u postgres psql
```

## SSH persistente

```bash
ssh -o ServerAliveInterval=30 -o ServerAliveCountMax=6 USUARIO@IP
```

## Permissões

```bash
sudo chown -R bragaus:bragaus /caminho/do/diretorio
sudo chmod -R u+rwx /caminho/do/diretorio
```
# Tmux - Comandos Uteis

Pequeno grimorio para navegar pelo `tmux` sem se perder no labirinto das sessoes.

## Atalhos principais

### Movimentacao e sessoes
- `Ctrl + b` `p` - voltar para a janela anterior
- `Ctrl + b` `c` - criar uma nova janela
- `Ctrl + b` `0`
- `Ctrl + b` `1`
- `Ctrl + b` `2`
- `Ctrl + b` `3`  
  - alternar entre janelas pelo numero

### Divisao de tela
- `Ctrl + b` `"` - dividir horizontalmente
- `Ctrl + b` `%` - dividir verticalmente

### Navegacao entre paineis
- `Ctrl + b` + setas - mover entre os paineis

### Listar e acessar sessoes
- `tmux ls` - listar todas as sessoes ativas
- `tmux a -t NUMERO` - anexar na sessao pelo numero

### Organizacao
- `Ctrl + b` `$` - renomear a sessao
- `Ctrl + b` `z` - focar / maximizar o painel atual
- `Ctrl + b` `w` - abrir modo interativo para escolher janelas

---

## Exemplo de uso

### Listar sessoes abertas
```bash
tmux ls
```

### Entrar em uma sessao especifica
```bash
tmux a -t 0
```

### Criar uma nova sessao
```bash
tmux
```

---

## Resumo rapido

| Atalho / Comando   | Acao |
|--------------------|------|
| `Ctrl + b p`       | Voltar para a janela anterior |
| `Ctrl + b c`       | Criar nova janela |
| `Ctrl + b 0..9`    | Ir para a janela pelo numero |
| `Ctrl + b "`       | Dividir horizontalmente |
| `Ctrl + b %`       | Dividir verticalmente |
| `Ctrl + b + setas` | Navegar entre paineis |
| `tmux ls`          | Listar sessoes ativas |
| `tmux a -t NUMERO` | Entrar em uma sessao |
| `Ctrl + b $`       | Renomear sessao |
| `Ctrl + b z`       | Maximizar/restaurar painel |
| `Ctrl + b w`       | Modo interativo de janelas |

---

## Nota

No `tmux`, o prefixo padrao e:

```bash
Ctrl + b
```

Ou seja, quase todos os atalhos comecam com esse prefixo.  
E como bater na porta da nave antes de entrar no compartimento certo.

---

# Gerar módulos NestJS em lote

Este script automatiza a criação de **controllers** e **services** para vários módulos de uma vez no NestJS.

## Script

```bash
for module in health auth users products orders payments downloads; do
  npx nest g controller modules/$module
  npx nest g service modules/$module
done
```

## O que ele faz

Para cada módulo listado, o loop executa:

- `npx nest g controller modules/<modulo>`
- `npx nest g service modules/<modulo>`

No caso acima, ele gera os módulos:

- `health`
- `auth`
- `users`
- `products`
- `orders`
- `payments`
- `downloads`

## Exemplo de uso

Rode diretamente no terminal, dentro da raiz do projeto NestJS:

```bash
for module in health auth users products orders payments downloads; do
  npx nest g controller modules/$module
  npx nest g service modules/$module
done
```

## Dica

Se quiser reutilizar isso depois, você pode salvar como um script shell, por exemplo:

```bash
vim gerar-modulos.sh
```

## Rodar for no terminal, exemplo:
```
for module in health auth users products orders payments downloads; do
  npx nest g controller modules/$module
  npx nest g service modules/$module
done
```

