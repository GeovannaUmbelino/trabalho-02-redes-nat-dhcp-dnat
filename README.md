# Trabalho 02 — Gateway FreeBSD: NAT, DHCP, DNAT e Firewall
 
Este documento descreve o roteador implantado, como reproduzi-lo, como validá-lo e quais são suas limitações.
 
As seções 1 a 11 descrevem a **configuração de referência**, a que os scripts geram. A pasta `arquivos_atuais/` guarda cópias, sem alteração, dos arquivos como ficaram no sistema **depois da apresentação**, com as modificações feitas durante a verificação a pedido do professor. A seção 12 documenta essas diferenças.
 
 
## Alunos
 
| Nome | Matrícula |
|------|-----------|
| Angélica Da Costa Campos | 221031256 |
| Geovanna Alves Umbelino | 232014450 |
| João Guilherme Capozzi Gonçalves | 232027476 |
| Vinicius Castelo Ferreira | 200062883 |
 
 
 
## 1. Resumo da solução
 
| Item | Valor |
|---|---|
| Sistema operacional | **FreeBSD puro** (versão: FreeBSD 15.1-RELEASE, amd64, instalado a partir da imagem `FreeBSD-15.1-RELEASE-amd64-dvd1.iso`), em hardware real. Não é pfSense, OPNsense nem outra derivação com pacote de gateway pronto |
| Hardware | Notebook com duas interfaces Ethernet: `ue0` (USB, WAN) e `re0` (RJ45 interna, LAN) |
| Rede de acesso (WAN) | `192.168.X.0/24`, gateway `192.168.X.1`; `ue0` obtém IP por DHCP |
| Rede LAN | `10.10.0.0/16` (faixa privada RFC 1918), gateway `10.10.0.1` |
| NAT | `10.10.0.0/16` → IP da `ue0` (`pf`) |
| DHCP | ISC DHCP 4.4 em `re0`; faixa dinâmica `10.10.1.1`–`10.10.1.254` |
| DNS entregue aos clientes | `164.41.101.4` (um dos servidores informados pelo professor) |
| Reserva DHCP | MAC `88:A4:C2:74:B3:5C` → sempre `10.10.0.100` |
| DNAT | TCP 80 da WAN → `10.10.0.100:8080` |
| Firewall ICMP | Bloqueia ping (echo-request) da LAN para fora do segmento |
 
```text
Rede do laboratório                 Gateway FreeBSD                 Rede privada
192.168.X.0/24                  pf (NAT/DNAT) + forwarding + dhcpd   10.10.0.0/16
 
PC da WAN ----------<WAN> [ue0] ============== [re0] <LAN>--------- Cliente
192.168.X.Y             IP via DHCP             10.10.0.1             10.10.0.100 (reservado)
```
 
## 2. Aplicações utilizadas
 
| Aplicação | Função |
|---|---|
| `pf` (nativo do FreeBSD) | NAT, DNAT (`rdr`) e filtragem de pacotes, incluindo o bloqueio de ping |
| `isc-dhcp44-server` (pacote) | Servidor DHCP da LAN, com reserva por MAC |
| `syslogd` (nativo) | Grava as mensagens do DHCP em `/var/log/dhcpd.log` |
| `dhclient` (nativo) | Obtém o IP da WAN por DHCP |
| `nc` / `ncat` | Servidor TCP na porta 8080 do cliente da LAN (teste do DNAT) |
| `telnet` | Cliente TCP na porta 80 do roteador, a partir da WAN |
| `tcpdump`, `pfctl`, `sysctl`, `ifconfig`, `netstat` | Verificação e diagnóstico |
 
## 3. Arquivos do projeto
 
```text
trabalho-02-redes-nat-dhcp-dnat/
├── LEIAME_FINAL.md            # este documento
├── config.sh                  # valores padrão e forçamento manual
├── lib/common.sh              # funções comuns dos scripts
├── scripts/
│   ├── ativar.sh              # configuração automática completa
│   ├── 00-detectar.sh         # detecta interfaces, modo da WAN e DNS
│   ├── 01-rede.sh             # configura LAN, WAN e forwarding
│   ├── 02-dhcp.sh             # instala e inicia o servidor DHCP
│   ├── 03-pf.sh               # configura NAT, DNAT e filtros
│   ├── reserva.sh             # descobre ou recebe o MAC e cria a reserva
│   ├── status.sh              # mostra o estado para apresentação
│   └── desfazer.sh            # remove a configuração e restaura backups
├── templates/
│   ├── dhcpd.conf.tpl         # modelo do DHCP
│   ├── pf.conf.tpl            # modelo clássico do PF
│   └── pf.conf.nat-to.tpl     # modelo alternativo do PF
├── arquivos_atuais/           # CÓPIAS DO ESTADO APÓS A APRESENTAÇÃO (seção 12)
│   ├── rc.conf
│   ├── dhcpd.conf
│   ├── pf.conf
│   └── comandossv.txt         # histórico dos comandos da sessão
└── testes/
    ├── router/                # testes executados no roteador
    └── cliente/               # testes executados em clientes LAN/WAN
```
 
Arquivos gerados no sistema:
 
| Arquivo | Função |
|---|---|
| `/etc/rc.conf` | Persistência dos IPs, DHCP, PF e encaminhamento |
| `/etc/pf.conf` | Regras carregadas pelo PF |
| `/usr/local/etc/dhcpd.conf` | Rede DHCP, faixa, DNS, gateway e reserva |
| `/etc/syslog.d/dhcpd.conf` | Direciona `local7` para `/var/log/dhcpd.log` |
| `/var/log/dhcpd.log` | Histórico de DISCOVER, OFFER, REQUEST e ACK |
| `/var/db/dhcpd/dhcpd.leases` | Concessões atuais de endereço DHCP |
| `*.pre-t2` | Backups dos arquivos originais, usados por `desfazer.sh` |
 
> Os scripts regeneram `/etc/rc.conf`, `/etc/pf.conf` e `/usr/local/etc/dhcpd.conf` a partir de `config.sh`. Os arquivos de `arquivos_atuais/` **não** são entrada dos scripts: são evidência do que foi alterado na apresentação (seção 12). `comandossv.txt` é um histórico de sessão e não deve ser executado como script.
 
## 4. Configuração de referência
 
É a configuração que os scripts geram e que os testes da seção 7 validam. O estado real após a apresentação, com as alterações pedidas pelo professor, está na seção 12.
 
### 4.1 `/etc/rc.conf`
 
```text
hostname="pcvini"
keymap="br.kbd"
ifconfig_re0="inet 10.10.0.1 netmask 255.255.0.0"
ifconfig_re0_ipv6="inet6 accept_rtadv"
sshd_enable="YES"
moused_nondefault_enable="NO"
dumpdev="AUTO"
 
ifconfig_ue0="DHCP"
 
gateway_enable="YES"
pf_enable="YES"
dhcpd_enable="YES"
dhcpd_ifaces="re0"
```
 
- `ifconfig_re0`: IP da LAN em `10.10.0.1/16`.
- `ifconfig_ue0="DHCP"`: a WAN pega IP da rede de acesso.
- `gateway_enable="YES"`: ativa o encaminhamento de pacotes (`net.inet.ip.forwarding=1`).
- `pf_enable="YES"`: carrega o PF no boot com `/etc/pf.conf`.
- `dhcpd_enable` e `dhcpd_ifaces="re0"`: servidor DHCP atende apenas a LAN.
### 4.2 `/usr/local/etc/dhcpd.conf`
 
```text
authoritative;
default-lease-time 600;
max-lease-time 7200;
option domain-name-servers 164.41.101.4;
log-facility local7;
ping-check false;
 
subnet 10.10.0.0 netmask 255.255.0.0 {
  range 10.10.1.1 10.10.1.254;
  option routers 10.10.0.1;
  option subnet-mask 255.255.0.0;
  option broadcast-address 10.10.255.255;
}
 
# BEGIN-RESERVA
host maquina-teste {
  hardware ethernet 88:A4:C2:74:B3:5C;
  fixed-address 10.10.0.100;
}
# END-RESERVA
```
 
- Clientes sem reserva recebem um IP entre `10.10.1.1` e `10.10.1.254`.
- O cliente com o MAC `88:A4:C2:74:B3:5C` recebe sempre `10.10.0.100`. Esse endereço fica **fora** da faixa dinâmica, então nunca é entregue a outro cliente.
- `log-facility local7`: as mensagens vão para o log próprio configurado no syslog (seção 5.4).
- `ping-check false`: o servidor não testa o IP com ping antes de oferecê-lo.
- O MAC deve ser o da placa **cabeada** do cliente, não o do Wi-Fi.
- Os comentários `BEGIN-RESERVA`/`END-RESERVA` são usados por `scripts/reserva.sh`; não os remova.
### 4.3 `/etc/pf.conf`
 
```text
wan_if    = "ue0"
lan_if    = "re0"
lan_net   = "10.10.0.0/16"
dnat_host = "10.10.0.100"
 
set skip on lo0
set block-policy drop
 
nat on $wan_if inet from $lan_net to any -> ($wan_if)
 
rdr on $wan_if inet proto tcp from any to ($wan_if) port 80 -> $dnat_host port 8080
 
pass all
block in on $wan_if all
pass in on $wan_if inet proto udp from any port 67 to any port 68
pass in on $wan_if inet proto icmp from any to ($wan_if) icmp-type echoreq
pass in on $wan_if inet proto tcp to $dnat_host port 8080
 
block in quick on $lan_if inet proto icmp from $lan_net to ! $lan_net icmp-type echoreq
```
 
| Regra | Efeito |
|---|---|
| `nat on ... -> ($wan_if)` | Traduz os IPs `10.10.x.x` para o IP atual da WAN |
| `rdr on ...` | Redireciona TCP 80 da WAN para `10.10.0.100:8080` |
| `pass all` | Libera o tráfego em geral (LAN → WAN, roteador → fora) |
| `block in on $wan_if all` | Nada novo entra pela WAN: isola a LAN |
| `pass in ... udp 67 → 68` | Permite a resposta DHCP na WAN |
| `pass in ... icmp echoreq` | Permite ping da WAN ao próprio roteador |
| `pass in ... port 8080` | Libera o destino do DNAT |
| `block in quick on $lan_if ... icmp echoreq` | Impede ping da LAN para fora do segmento; o ping ao gateway `10.10.0.1` continua funcionando |
 
Para trocar o equipamento do DNAT, altere só a variável `dnat_host` (e a reserva DHCP, se for o mesmo equipamento).
 
## 5. Como implementar
 
Os scripts de automação foram usados apenas em uma etapa inicial, para ganhar tempo no dia do laboratório; as configurações posteriores, feitas durante os testes no laboratório, foram realizadas manualmente. Também tínhamos o plano B de fazer toda a configuração manualmente, caso a automação não funcionasse. Durante a apresentação, foram feitas modificações a pedido do professor, para fins de teste e apresentação.
 
### 5.1 Preparação (antes do laboratório, com Internet)
 
```sh
pkg install -y isc-dhcp44-server
pkg info isc-dhcp44-server
```
 
Leve o projeto ao notebook (por exemplo, por pendrive) e extraia:
 
```sh
gpart show
mount -t msdosfs /dev/da1s1 /mnt
cp /mnt/trabalho-02-redes-nat-dhcp-dnat.zip /root/
umount /mnt
cd /root
tar xf trabalho-02-redes-nat-dhcp-dnat.zip
cd trabalho-02-redes-nat-dhcp-dnat
```
 
O dispositivo (`da1s1`) pode mudar; use o resultado de `gpart show`.
 
### 5.2 Cabos
 
- Cabo da rede do laboratório na interface WAN (`ue0`, USB).
- Cabo do cliente de teste na interface LAN (`re0`).
- **Nunca** ligar a LAN ao switch ou ao cabo da rede do laboratório.
### 5.3 Opção A — configuração automática
 
```sh
sh scripts/ativar.sh
```
 
Executa, em ordem: `00-detectar.sh` (interfaces, WAN e DNS), `01-rede.sh` (LAN e forwarding), `02-dhcp.sh`, `03-pf.sh`, `reserva.sh` (espera o cliente pedir IP e descobre o MAC) e `testes/router/rodar-todos.sh`.
 
O script pode aguardar até três minutos pelo cliente da LAN. No cliente, renove o endereço:
 
```text
Windows:  ipconfig /release  e  ipconfig /renew
Linux:    sudo dhclient -r <placa>  e  sudo dhclient -v <placa>
```
 
Para configurar sem esperar o cliente, ou informar o MAC diretamente:
 
```sh
sh scripts/ativar.sh --sem-cliente
sh scripts/reserva.sh                    # descobre o MAC
sh scripts/reserva.sh 88:a4:c2:74:b3:5c  # informa o MAC
```
 
Se a detecção errar as interfaces, edite `config.sh` (exemplo abaixo), apague `config.auto` e rode de novo:
 
```sh
WAN_IF="ue0"
LAN_IF="re0"
WAN_MODE="dhcp"          # ou "static" com WAN_IP, WAN_MASK e WAN_GW
DNS_SERVER="164.41.101.4"
STATIC_HOST_MAC="88:a4:c2:74:b3:5c"
STATIC_HOST_IP="10.10.0.100"
DNAT_TARGET_IP="10.10.0.100"
```
 
```sh
rm -f config.auto
sh scripts/ativar.sh
```
 
### 5.4 Opção B — configuração manual (passo a passo)
 
**1. Descobrir as interfaces** (a da rota padrão é a WAN):
 
```sh
ifconfig -l
usbconfig list
route -n get default
```
 
**2. Rede e encaminhamento:**
 
```sh
sysrc gateway_enable=YES
sysctl net.inet.ip.forwarding=1
sysrc "ifconfig_re0=inet 10.10.0.1 netmask 255.255.0.0"
ifconfig re0 inet 10.10.0.1 netmask 255.255.0.0 up
```
 
**3. WAN por DHCP** (padrão deste trabalho):
 
```sh
sysrc "ifconfig_ue0=DHCP"
dhclient ue0
```
 
**3b. WAN com IP fixo** (somente se o professor fornecer os valores):
 
```sh
sysrc "ifconfig_ue0=inet 192.168.X.Y netmask 255.255.255.0"
sysrc defaultrouter=192.168.X.1
ifconfig ue0 inet 192.168.X.Y netmask 255.255.255.0
route -n add default 192.168.X.1
```
 
**4. DHCP:** crie `/usr/local/etc/dhcpd.conf` com o conteúdo da seção 4.2 (ajustando o MAC, se necessário) e valide:
 
```sh
dhcpd -t -cf /usr/local/etc/dhcpd.conf
sysrc dhcpd_enable=YES
sysrc dhcpd_ifaces="re0"
```
 
**5. Log do DHCP** (necessário para consultar as leases em arquivo de log):
 
```sh
echo 'local7.*    /var/log/dhcpd.log' > /etc/syslog.d/dhcpd.conf
touch /var/log/dhcpd.log
service syslogd restart
service isc-dhcpd restart
service isc-dhcpd status
```
 
**6. PF:** crie `/etc/pf.conf` com o conteúdo da seção 4.3, valide e aplique:
 
```sh
pfctl -nf /etc/pf.conf        # só valida; não deve imprimir erros
sysrc pf_enable=YES
service pf start
pfctl -f /etc/pf.conf
pfctl -e                      # se o PF ainda não estiver habilitado
```
 
Se a sintaxe `nat on`/`rdr on` for rejeitada, use o modelo alternativo (`templates/pf.conf.nat-to.tpl`):
 
```text
pass all
match out on $wan_if inet from $lan_net to any nat-to ($wan_if)
match in on $wan_if inet proto tcp from any to ($wan_if) port 80 rdr-to $dnat_host port 8080
```
 
**7. Persistência:** confira se o `/etc/rc.conf` ficou como na seção 4.1.
 
### 5.5 Ajustes comuns durante uma verificação
 
| Solicitação | Alteração |
|---|---|
| Trocar WAN ou LAN | `WAN_IF`/`LAN_IF` em `config.sh`, e `wan_if`/`lan_if` em `/etc/pf.conf` |
| IP fixo na WAN | `WAN_MODE="static"`, `WAN_IP`, `WAN_GW` (ou seção 5.4, item 3b) |
| Trocar o DNS | `DNS_SERVER` em `config.sh` ou `option domain-name-servers` em `dhcpd.conf` |
| Trocar o MAC reservado | `sh scripts/reserva.sh <MAC>` ou editar o bloco `host` |
| Trocar o equipamento do DNAT | `dnat_host` em `pf.conf` (ou `DNAT_TARGET_IP` em `config.sh`) |
| Trocar portas do DNAT | `port 80` e `port 8080` na regra `rdr` e na regra `pass ... port 8080` |
 
Após qualquer edição manual, valide (`dhcpd -t ...` ou `pfctl -nf /etc/pf.conf`) antes de reiniciar o serviço.
 
## 6. Lista de testes (requisito → teste)
 
| Requisito do enunciado | Teste | Seção |
|---|---|---|
| Roteador funcional (WAN, LAN, forwarding, PF, DHCP) | Estado do roteador | 7.1 |
| DHCP e reserva por MAC | IP `10.10.0.100` para o MAC reservado; faixa dinâmica para os demais | 7.2 |
| Leases em arquivos de log | `dhcpd.leases` e `dhcpd.log` | 7.2 |
| Validar conectividade | Ping ao gateway e consulta DNS | 7.3, 7.4 |
| Tradução de endereço (NAT) | Estados do PF e `tcpdump` | 7.4 |
| Isolamento de segmento | Acesso da WAN à LAN deve falhar | 7.7 |
| Firewall contra ping para fora | Ping da LAN para a WAN sem resposta | 7.5 |
| DNAT 80 → 8080 com netcat/telnet | Servidor na LAN, `telnet` pela WAN | 7.6 |
 
Os testes automáticos do roteador rodam com `sh testes/router/rodar-todos.sh`; o resultado esperado é `TODOS OS TESTES DO ROTEADOR PASSARAM`. `sh scripts/status.sh` mostra o estado geral para apresentação.
 
## 7. Como validar
 
Os testes abaixo valem para a configuração de referência (seção 4), com o cliente reservado em `10.10.0.100`. Para o estado após a apresentação (seção 12), os endereços de cliente mudam para `10.10.1.x`.
 
### 7.1 Estado do roteador
 
```sh
ifconfig ue0 | grep -E "inet |status"
ifconfig re0 | grep -E "inet |status"
sysctl net.inet.ip.forwarding
netstat -rn -f inet | grep default
pfctl -si | head -2
service isc-dhcpd status
```
 
Esperado: WAN com IP `192.168.X.Y` e `status: active`; LAN em `10.10.0.1/16` e `status: active`; forwarding `1`; rota padrão; PF `Enabled`; DHCP em execução.
 
### 7.2 DHCP, reserva e leases
 
No cliente da LAN (Windows: `ipconfig /release`, `/renew`, `/all`; Linux: `sudo dhclient -r <placa>`, `sudo dhclient -v <placa>`, `ip -4 addr show <placa>`).
 
Esperado: IP `10.10.0.100`, máscara `255.255.0.0`, gateway `10.10.0.1`, DNS `164.41.101.4`, servidor DHCP `10.10.0.1`. Um cliente sem reserva recebe um IP entre `10.10.1.1` e `10.10.1.254`.
 
No roteador, conferir leases e logs:
 
```sh
cat /var/db/dhcpd/dhcpd.leases
tail -20 /var/log/dhcpd.log
grep -A3 "host maquina-teste" /usr/local/etc/dhcpd.conf
```
 
Devem aparecer o lease de `10.10.0.100`, as etapas DHCPDISCOVER, DHCPOFFER, DHCPREQUEST e DHCPACK, e o MAC reservado.
 
### 7.3 Conectividade com o gateway
 
No cliente: `ping 10.10.0.1`. Esperado: respostas, 0% de perda.
 
### 7.4 DNS e NAT
 
Não use ping para provar o NAT, pois o ping da LAN para fora é bloqueado. No cliente:
 
```sh
nslookup unb.br 164.41.101.4      # Windows ou Linux
host unb.br 164.41.101.4          # Linux
```
 
No roteador:
 
```sh
pfctl -ss | grep '('
```
 
Esperado, uma linha como:
 
```text
ue0 udp 192.168.X.Y:porta (10.10.0.100:porta) -> 164.41.101.4:53
```
 
O endereço fora dos parênteses é o IP da WAN; o de dentro é o IP privado do cliente. Isso comprova a tradução. Opcionalmente, `tcpdump -ni ue0 udp port 53` mostra o IP da WAN como origem e `tcpdump -ni re0 udp port 53` mostra o IP privado.
 
### 7.5 Ping bloqueado para fora
 
No cliente da LAN:
 
```text
ping 192.168.X.1        # gateway da rede do laboratório
ping 164.41.101.4
```
 
Esperado: nenhum responde. `ping 10.10.0.1` continua respondendo. No roteador, o contador da regra deve aumentar:
 
```sh
pfctl -vsr | grep -A3 "quick on re0"
```
 
### 7.6 DNAT da porta 80 para 8080
 
No cliente `10.10.0.100`, abra o servidor TCP:
 
```sh
sh testes/cliente/servidor-8080.sh
# ou manualmente:
while true; do nc -l 8080; done
# Windows:
ncat -l 8080 -k
```
 
Em **outro computador da rede do laboratório (WAN)**:
 
```text
telnet IP_DA_WAN 80
```
 
Use o IP real da WAN do notebook, não o da LAN. Digite `oi` e pressione Enter: o texto deve aparecer no terminal do servidor da porta 8080. No roteador, durante a conexão:
 
```sh
pfctl -sn
pfctl -ss | grep 8080
```
 
Esperado: regra de redirecionamento da porta 80 para `10.10.0.100:8080` e um estado de conexão relacionado.
 
### 7.7 Isolamento da LAN a partir da WAN
 
O computador da WAN adiciona uma rota para a LAN pelo notebook:
 
```text
Linux:    sudo ip route add 10.10.0.0/16 via IP_DA_WAN
Windows:  route add 10.10.0.0 mask 255.255.0.0 IP_DA_WAN   (como administrador)
```
 
Depois tenta alcançar o cliente:
 
```text
ping 10.10.0.100
nc -z -w 3 10.10.0.100 22
```
 
Esperado: ping sem resposta e porta 22 sem conexão. Não use a porta 8080 neste teste, pois ela é liberada de propósito pelo DNAT. Ao final, remova a rota:
 
```text
Linux:    sudo ip route del 10.10.0.0/16
Windows:  route delete 10.10.0.0
```
 
## 8. Comandos úteis para apresentação
 
```sh
sh scripts/status.sh
pfctl -si | head -2
pfctl -sn          # NAT e DNAT
pfctl -sr          # regras de filtro
pfctl -ss          # estados ativos
service isc-dhcpd status
cat /usr/local/etc/dhcpd.conf
cat /var/db/dhcpd/dhcpd.leases
tail -20 /var/log/dhcpd.log
```
 
## 9. Problemas frequentes
 
| Sintoma | Verificação ou solução |
|---|---|
| Menos de duas interfaces | Conectar o adaptador USB e conferir `ifconfig -l` |
| WAN sem IP | Verificar cabo e executar `dhclient ue0`; sem DHCP, usar IP fixo (5.4, item 3b) |
| WAN e LAN trocadas | Forçar `WAN_IF` e `LAN_IF` em `config.sh` e ajustar `pf.conf` |
| LAN com `no carrier` | Verificar o cabo entre notebook e cliente |
| DHCP não inicia | `dhcpd -t -cf /usr/local/etc/dhcpd.conf` |
| Cliente sem IP | Conferir `dhcpd`, o cabo, `re0` e `/var/log/dhcpd.log` |
| Cliente com IP, mas sem DNS | Conferir forwarding (`sysctl net.inet.ip.forwarding`) e a regra NAT |
| PF rejeita a sintaxe | `pfctl -nf /etc/pf.conf` e usar o modelo alternativo (5.4, item 6) |
| Cliente recebe IP diferente do reservado | Conferir o MAC da placa cabeada; repetir release/renew duas vezes |
| DNAT não funciona | Servidor deve estar na porta 8080 de `dnat_host`; validar com `pfctl -sn` |
| `/var/log/dhcpd.log` vazio | Conferir `/etc/syslog.d/dhcpd.conf`, criar o arquivo com `touch` e reiniciar `syslogd` |
 
## 10. Desfazer a configuração
 
```sh
sh scripts/desfazer.sh
```
 
Para o DHCP e o PF, restaura `/etc/pf.conf` e `/usr/local/etc/dhcpd.conf` dos backups `.pre-t2`, remove as configurações criadas no `/etc/rc.conf`, remove o IP da LAN, desativa o forwarding e apaga `config.auto`. Não altera o IP da WAN.
 
## 11. Limitações conhecidas
 
- Somente IPv4.
- NAT muitos-para-um: toda a LAN compartilha o IP da WAN.
- Exige hardware real com ao menos duas interfaces de rede. O enunciado não admite implantação em ambiente virtualizado.
- O bloqueio de ping cobre o echo-request ICMP originado na LAN com destino fora de `10.10.0.0/16`; outros tipos de ICMP não são bloqueados. Por isso, ping da LAN ao IP da WAN do próprio notebook também é bloqueado.
- A entrada pela WAN é bloqueada por padrão, exceto DHCP, ping ao roteador e o DNAT (TCP 80 → `10.10.0.100:8080`). Esse destino também fica acessível diretamente na porta 8080 por quem tiver rota para a LAN.
- O DNAT atende um único equipamento (`dnat_host`); o servidor TCP precisa estar rodando na porta 8080 dele.
- O servidor DHCP (`isc-dhcp44-server`) precisa estar instalado antes do laboratório.
- A faixa dinâmica tem 254 endereços (`10.10.1.1`–`10.10.1.254`), embora a LAN seja /16.
- O IP da WAN vem por DHCP; se mudar, o NAT acompanha (`($wan_if)`), mas o `telnet` deve usar o IP atual.
- Os scripts regeneram os arquivos de configuração; edições manuais podem ser sobrescritas pela próxima execução automática.
## 12. Estado dos arquivos após a apresentação (`arquivos_atuais/`)
 
Durante a verificação, o professor pediu testes e alterações, e os arquivos foram editados no próprio sistema. As cópias em `arquivos_atuais/` foram mantidas **exatamente como ficaram**, para documentar essas modificações. Elas não substituem a configuração de referência (seção 4) e não são entrada dos scripts.
 
| Arquivo | Estado registrado |
|---|---|
| `rc.conf` | Igual à referência em função: `re0` em `10.10.0.1/16`, `ue0` por DHCP, `gateway_enable`, `pf_enable`, `dhcpd_enable`, `dhcpd_ifaces="re0"`. Mantém linhas comentadas de tentativas antigas (`#inconfig_re0`, `#getaway_enable`, `#defaulrouter`), que o FreeBSD ignora |
| `dhcpd.conf` | Rede `10.10.0.0/16`, faixa `10.10.1.1`–`10.10.1.254`, DNS `164.41.101.4`, `ping-check false`; bloco da reserva **comentado** |
| `pf.conf` | NAT na `ue0`, DNAT para uma tabela de hosts, regra de bloqueio de ping **comentada** |
| `comandossv.txt` | Histórico da sessão: reinícios do DHCP, limpeza de leases, edições, validações do PF e diagnósticos |
 
### Diferenças em relação à configuração de referência
 
| Item | Referência (seções 4 a 11) | Após a apresentação |
|---|---|---|
| Reserva DHCP | ativa: `88:A4:C2:74:B3:5C` → `10.10.0.100` | bloco comentado, com `10.10.1.2` (dentro da faixa dinâmica) |
| Alvo do DNAT | `$dnat_host` = `10.10.0.100`, porta 8080 | tabela `<dnat_hosts>` com `10.10.1.1` a `10.10.1.7`, porta 8080 (a documentação da sessão cita `10.10.1.6`) |
| Liberação do DNAT na WAN | `pass in ... to $dnat_host port 8080` | `pass in ... to <dnat_hosts> port 8080` |
| Ping da LAN para fora | bloqueado (`block in quick on re0 ...`) | regra comentada, portanto **inativa** |
| `rc.conf` | sem linhas comentadas | linhas antigas comentadas (sem efeito) |
 
### Observações sobre o estado registrado
 
- **Tabela `<dnat_hosts>`:** contém `10.10.15` no lugar de `10.10.1.5`. Esse valor não é um IP válido no formato `10.10.1.x` e provavelmente é erro de digitação feito durante a edição ao vivo; o PF pode rejeitar o arquivo ao validar com `pfctl -nf`.
- **Reserva e ping:** como o bloco `host` e a regra de bloqueio de ICMP estão comentados, esse estado não demonstra a reserva por MAC nem o bloqueio de ping. Essas demonstrações valem para a configuração de referência.
- **Testes:** no estado após a apresentação, o cliente recebe um IP dinâmico `10.10.1.x`, e o DNAT é testado nesse endereço. Fora isso, a sequência da seção 7 é a mesma.
### Voltar à configuração de referência
 
```sh
sh scripts/ativar.sh                 # regenera rc.conf, dhcpd.conf e pf.conf a partir de config.sh
sh scripts/reserva.sh 88:a4:c2:74:b3:5c
```
 
Ou aplique manualmente os conteúdos das seções 4.1, 4.2 e 4.3, validando antes com `dhcpd -t -cf /usr/local/etc/dhcpd.conf` e `pfctl -nf /etc/pf.conf`.
 
