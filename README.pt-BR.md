# Rogue Touchdown – Servidor Dedicado

Como hospedar uma sala multiplayer de [Rogue Touchdown](https://roguetouchdown.com) no Linux, em **x86_64** ou **ARM64**.

Um servidor dedicado roda a escaramuça online (TEAM DEATHMATCH ou DEFENSE OF THE AIRSPACE) sem ninguém jogando nele:
os jogadores entram pela lista de servidores do jogo (ou pelo IP), bots ocupam os lugares vazios e uma partida nova
começa sozinha quando a anterior termina.

*Read in English: [README.md](README.md)*

Este repositório tem só documentação e configuração (Docker, systemd). O servidor é um único executável por
arquitetura, publicado a cada versão.

## Requisitos

- Linux em x86_64 (PC, VPS comum) ou ARM64 (Raspberry Pi 4/5 com sistema de 64 bits, Ampere da Oracle Cloud, AWS Graviton),
  com glibc 2.35 ou mais nova no x86_64 (Debian 12, Ubuntu 22.04 ou posteriores) ou 2.34 no ARM64 (Debian 12, Ubuntu
  22.04, Raspberry Pi OS Bookworm, Oracle Linux 9 ou posteriores). A imagem Docker traz a sua.
- Uns 600 MB de RAM livres e um núcleo de CPU por sala.
- Portas UDP 27015 e 27016 acessíveis pela internet (veja [Firewall](#firewall)).
- **O servidor e os jogadores precisam estar na mesma versão do jogo.**

## Baixar

| Arquivo | Máquina |
|---|---|
| `RogueTouchdown-server-<versão>-linux-x86_64.zip` | Linux x86_64 |
| `RogueTouchdown-server-<versão>-linux-arm64.zip` | Linux ARM64 |

Baixe na página de [Releases](https://github.com/reiserfs/rogue-touchdown-server/releases). Cada zip tem um
executável (os dados do jogo vão dentro dele). Confira o download com o `SHA256SUMS.txt` da versão:

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt
```

Não há pacote de servidor para Windows nem macOS: lá, o jogo completo roda como servidor com a mesma linha de
comando (acrescente `--headless`).

## Rodar

```bash
unzip RogueTouchdown-server-<versão>-linux-x86_64.zip
./RogueTouchdown-server.x86_64 --headless -- --server --bots=3 --server-name="Minha Sala"
```

No ARM64 o executável é `RogueTouchdown-server.arm64`. As opções do jogo vão depois do `--`.

## Opções

| Opção | Uso |
|---|---|
| `--port=N` | Porta do jogo (padrão 27015, UDP). A porta de consulta da lista é a seguinte (27016, UDP); vários servidores na mesma máquina vão de 2 em 2 (27015, 27017, 27019…). |
| `--bots=N` | Bots por time, de 0 a 5. Quem entra ocupa o lugar de um bot. |
| `--score=N` | Pontos para vencer (no mínimo 50). |
| `--missiles` | AIM-9, AGM-65 e bombas na tela de decolagem. |
| `--time=0\|1\|2` | Dia, noite ou amanhecer. |
| `--weather=0..5` | 0 limpo, 1 chuva fraca, 2 tempestade, 3 neve, 4 dinâmico (começa limpo e a cada 5 min muda entre limpo, chuva fraca e tempestade), 5 aleatório a cada partida. |
| `--max-rank=2..6` | Rank máximo das aeronaves. |
| `--rank-unlock` | Ranks liberados pelos pontos de cada piloto na partida. |
| `--pad-assist` | Permite a trava do canhão (MIRA ASSISTIDA) a quem joga no gamepad ou na tela de toque. Desligada por padrão. |
| `--mode=0\|1` | 0 TEAM DEATHMATCH, 1 DEFENSE OF THE AIRSPACE (DotAir). |
| `--map=ID` | Um mapa só, do modo escolhido (padrão: o primeiro mapa do modo). |
| `--maps=a,b,c` | Rotação de mapas. DotAir: `cidade_dividida`, `corredores_da_morte`, `rei_dos_mares`. TEAM DEATHMATCH: `arena`, `selva_de_pedra`, `guerra_do_petroleo`. A rotação pode misturar modos; `modo:mapa` escolhe o modo quando preciso. |
| `--matches-per-map=N` | Partidas terminadas em cada mapa antes do próximo (padrão 1). |
| `--server-name="…"` | Nome na lista de servidores. |
| `--motd="…"` | Mensagem que cada jogador recebe ao entrar. |
| `--announce` | Põe o servidor na lista de servidores do jogo. Não precisa de conta: veja [A lista de servidores](#a-lista-de-servidores). |
| `--server-token=rts_…` | Opcional: anuncia o servidor no nome de uma conta de Rogue Touchdown. |
| `--admin-password-file=CAMINHO` | Arquivo com a senha do admin remoto (veja [Admin remoto](#admin-remoto)). Sem ele não há admin remoto. |
| `--guests` | Aceita jogadores sem conta do launcher, com o nome que digitaram. Só para LAN e testes. |

Os jogadores entram com a conta do launcher: o servidor confere o token da conta e usa o nome dela. Sem
`--guests`, quem entra sem conta é recusado com "ENTRE PELO LAUNCHER PARA JOGAR ONLINE".

## Firewall

Abra as portas UDP 27015 e 27016 (a lista só mostra servidores que respondem na porta de consulta):

```bash
sudo ufw allow 27015:27016/udp                                                          # Ubuntu/Debian com ufw
sudo firewall-cmd --permanent --add-port=27015-27016/udp && sudo firewall-cmd --reload  # Fedora/RHEL
```

Na nuvem (Oracle, AWS, GCP…) libere as mesmas portas UDP também nas regras de rede da instância. Em casa,
redirecione-as no roteador para a máquina do servidor.

## Como serviço (systemd)

Para o servidor subir com a máquina e voltar sozinho se cair, um usuário próprio e um serviço de usuário do
systemd:

```bash
sudo useradd -m -s /bin/bash rogue
sudo loginctl enable-linger rogue        # o serviço roda sem ninguém logado e sobe no boot
sudo -iu rogue
mkdir -p ~/rogue ~/.config/systemd/user
unzip RogueTouchdown-server-<versão>-linux-x86_64.zip -d ~/rogue
mv ~/rogue/RogueTouchdown-server.* ~/rogue/rogue-server
```

Copie [`systemd/rogue-server.service`](systemd/rogue-server.service) para `~/.config/systemd/user/` e
[`systemd/server.env.example`](systemd/server.env.example) para `~/rogue/server.env`, e ajuste as opções nele.
Para o admin remoto, grave a senha em `~/rogue/admin_password` e deixe só o usuário ler:

```bash
printf '%s' 'sua-senha' > ~/rogue/admin_password && chmod 600 ~/rogue/admin_password
```

Depois:

```bash
systemctl --user daemon-reload
systemctl --user enable --now rogue-server
journalctl --user -u rogue-server -f     # o log da sala
```

## Docker

A pasta [`docker/`](docker) tem um `Dockerfile` e um `docker-compose.yml` para x86_64 e ARM64. Ponha nela o(s) zip(s)
do servidor de uma versão e:

```bash
docker build --build-arg VERSION=<versão> -t rogue-touchdown-server:<versão> .
docker run -d --name rogue-server --restart unless-stopped \
  -p 27015:27015/udp -p 27016:27016/udp -v rogue-data:/data \
  -e BOTS=3 -e MISSILES=true -e SERVER_NAME="Minha Sala" -e ADMIN_PASSWORD=... \
  rogue-touchdown-server:<versão>
```

ou ajuste o `docker-compose.yml` e rode `VERSION=<versão> docker compose up -d --build`.

- Variáveis (vazias = padrão do jogo): `PORT`, `BOTS`, `SCORE`, `MISSILES`, `TIME`, `WEATHER`, `MAX_RANK`,
  `RANK_UNLOCK`, `MODE`, `MAP`, `MAPS`, `MATCHES_PER_MAP`, `SERVER_NAME`, `MOTD`, `ANNOUNCE`, `SERVER_TOKEN`,
  `ADMIN_PASSWORD` (ou `ADMIN_PASSWORD_FILE`, p. ex. um secret em `/run/secrets/`). `MISSILES`, `RANK_UNLOCK` e
  `ANNOUNCE` ligam com `true` ou `1`. Qualquer outra opção vai depois do nome da imagem.
- Mudando `PORT`, publique `PORT` e `PORT+1` (UDP) com os mesmos números dentro e fora do container.
- O servidor roda como usuário sem privilégios (uid 10001). Bans, mudanças dos admins e a fila de stats ficam no
  volume `/data`.
- O `HEALTHCHECK` pergunta à porta de consulta, como a lista de servidores: `docker ps` mostra `healthy`.
- Imagem multi-arquitetura: `docker buildx build --platform linux/amd64,linux/arm64 ...` com os dois zips na pasta.

## A lista de servidores

Aparecer na lista é opcional: sem `--announce` a sala continua aberta para quem tem o endereço (os jogadores
entram pelo IP), só não aparece na lista do jogo.

Com `--announce`, o servidor se põe na lista sem conta e sem cadastro. Na primeira vez que roda ele gera a própria
chave aleatória e a guarda na pasta de dados dele (`server_key.txt`, em
`~/.local/share/godot/app_userdata/Rogue Touchdown/`, ou no volume `/data` no Docker); o log mostra o id da chave,
nunca a chave. A lista:

- pega o endereço do servidor da própria conexão, então uma chave só põe na lista a máquina em que roda;
- prende o endereço e a porta à primeira chave que os anuncia, então ninguém toma nem tira a sua entrada enquanto
  o seu servidor continuar se anunciando (a cada minuto; uma entrada 3 minutos sem aviso sai da lista);
- aceita até 8 servidores na lista por endereço.

**Guarde o `server_key.txt` em segredo e faça backup** se quiser a mesma identidade depois de reinstalar. Se ele
vazar, apague e reinicie: o servidor gera outro.

## Admin remoto

No jogo, `~` abre o console. Numa sala com admin remoto, `/rcon login <senha>` (a senha não trafega: o servidor
manda um desafio e o jogo responde com um HMAC dele) e depois `/rcon <comando>`. `/rcon help` lista todos. Os
principais:

| Comando | Faz |
|---|---|
| `status`, `players`, `maps`, `rules`, `bans` | Mostram a sala. |
| `map <mapa>` | Troca o mapa agora (todo mundo recarrega). |
| `next`, `restart` | Próximo mapa da rotação; recomeça a partida. |
| `rotation a,b,c`, `matches <n>` | Rotação e partidas por mapa. |
| `set <regra> <valor>` | `bots`, `score`, `time`, `weather`, `missiles`, `gun_assist`, `pad_assist`, `max_rank`, `rank_unlock`; vale a partir da próxima partida. |
| `weather <0..3>` | Muda o clima para todos na hora. |
| `kick`, `ban`, `unban` | Bans pela conta e pelo IP. |
| `say`, `motd`, `name` | Mensagem, boas-vindas, nome da sala. |
| `reset` | Apaga as mudanças dos admins e volta às opções da linha de comando. |

Três senhas erradas expulsam. Cada comando aparece no log do servidor como `[admin] nome: comando`.

O servidor guarda o que os admins mudam (regras, rotação, nome, boas-vindas) em
`~/.local/share/godot/app_userdata/Rogue Touchdown/server_admin.cfg`, que vale por cima da linha de comando quando
o serviço reinicia (`/rcon reset` apaga), e os bans em `server_bans.cfg` ao lado. No Docker os dois ficam no volume
`/data`.

## Atualizar

Pare o servidor, troque o executável pelo da versão nova e inicie de novo. Os jogadores precisam da mesma versão,
então atualize quando sair uma versão nova do jogo.

```bash
systemctl --user stop rogue-server
unzip -o RogueTouchdown-server-<versão-nova>-linux-x86_64.zip -d ~/rogue
mv ~/rogue/RogueTouchdown-server.x86_64 ~/rogue/rogue-server
systemctl --user start rogue-server
```

No Docker, gere a imagem de novo com a nova `VERSION` e recrie o container.

## Problemas comuns

- **A sala não aparece na lista:** confira o `--announce`, as linhas `[net]` do log (dizem se a lista aceitou o
  servidor) e se a porta UDP 27016 (consulta) está aberta de fora, no firewall e nas regras de rede da nuvem.
- **"Outro servidor já anuncia este endereço e porta":** outra chave anunciou a mesma porta nesta máquina há menos
  de 3 minutos, por exemplo uma cópia do servidor com outra pasta de dados. Pare a cópia ou use outra `--port`.
- **Ninguém consegue entrar:** os jogadores precisam da mesma versão do servidor, e a porta UDP 27015 aberta.
- **"ENTRE PELO LAUNCHER PARA JOGAR ONLINE":** o jogador abriu o jogo sem o launcher, ou não tem conta.
- **Logs:** `journalctl --user -u rogue-server -f`, ou `docker logs -f rogue-server`. Mostram quem entrou, quem foi
  recusado e cada comando de admin.
