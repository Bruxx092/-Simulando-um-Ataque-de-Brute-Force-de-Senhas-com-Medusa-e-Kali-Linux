# Diário de Troubleshooting — Laboratório de Cibersegurança

Este documento registra os problemas técnicos encontrados durante a montagem e execução do laboratório no VirtualBox, detalhando sintomas, causa raiz, solução aplicada e comandos de referência.

---

## Dificuldade #01 — Erro `E_FAIL (0x80004005)` ao criar rede Host-Only no VirtualBox

- **Data:** 2026-12-17
- **Ambiente:** Windows (Host) + Oracle VirtualBox `7.2.22.25245`
- **Status:** Resolvido

### Sintoma
Mesmo após reinstalar o VirtualBox, a tentativa de criar uma nova interface de rede **Host-Only** no gerenciador de redes falhava com o erro:

```text
E_FAIL (0x80004005)
```

### Diagnóstico e Causa Raiz
1. Os arquivos do driver (`VBoxNetAdp6.inf`, `VBoxNetAdp6.sys` e `VBoxNetAdp6.cat`) existiam normalmente em `C:\Program Files\Oracle\VirtualBox\drivers\network\netadp6\`.
2. Porém, ao listar os drivers registrados no Windows (`pnputil /enum-drivers`), constava apenas o driver principal `vboxsup.inf` (`oem104.inf`, classe `System`). O pacote `VBoxNetAdp6.inf` **não estava registrado no Driver Store do Windows** (`C:\Windows\System32\DriverStore`).
3. Além disso, havia um adaptador anterior corrompido/desabilitado (`ROOT\NET\0000`, `CM_PROB_DISABLED` / `Ethernet 7` com status `Not Present`), resquício de tentativas anteriores que falharam.

> **Nota técnica:** O problema não era ausência em variáveis de ambiente (`PATH`), mas sim falta de registro e validação de assinatura do pacote `.inf` no **Driver Store** do Windows.

### Solução Aplicada
1. Encerramento forçado de todos os processos em execução do VirtualBox (`VirtualBox`, `VBoxSVC` e `VBoxSDS`).
2. Registro e instalação manual do driver `VBoxNetAdp6.inf` no Driver Store como **Administrador** via `pnputil`, publicado como `oem105.inf` (classe `Net`, versão `7.2.22.25245`).
3. Criação da interface Host-Only pela linha de comando com `VBoxManage hostonlyif create` (código de saída `0`). Como o dispositivo antigo `ROOT\NET\0000` permanecia desabilitado, o Windows e o VirtualBox criaram o adaptador funcional como **`VirtualBox Host-Only Ethernet Adapter #2`** (`ROOT\NET\0001`, `Ethernet 8`, status PnP `OK` / `CM_PROB_NONE`).

### Comandos e Evidências
**1. Verificação dos drivers registrados antes da correção:**
```powershell
pnputil /enum-drivers | Select-String -Pattern 'VBox|Oracle' -Context 2,3
```

**2. Encerramento dos processos, registro do driver e criação da interface (como Administrador):**
```powershell
Stop-Process -Name '*VirtualBox*','*VBox*' -Force -ErrorAction SilentlyContinue
pnputil.exe /add-driver "C:\Program Files\Oracle\VirtualBox\drivers\network\netadp6\VBoxNetAdp6.inf" /install
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" hostonlyif create
```

**3. Verificação final da interface criada (`VBoxManage list hostonlyifs`):**
```text
Name:            VirtualBox Host-Only Ethernet Adapter #2
DHCP:            Disabled
IPAddress:       192.168.72.1
NetworkMask:     255.255.255.0
IPV6NetworkMaskPrefixLength: 64
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter #2
```

---

## Dificuldade #02 — Metasploitable 2 sem endereço IPv4 na interface `eth0`

- **Data:** 2026-12-17
- **Ambiente:** VM Metasploitable 2 conectada ao adaptador `VirtualBox Host-Only Ethernet Adapter #2`
- **Status:** Em análise / Pendente de aplicação da correção

### Sintoma
Ao executar `ip a` dentro da máquina virtual Metasploitable 2, a interface `eth0` apresentava apenas um endereço IPv6 *link-local* (`fe80::...`), sem atribuição de endereço IPv4 na faixa `192.168.72.0/24`.

### Causa Raiz
Conforme confirmado na saída do comando `VBoxManage list hostonlyifs` (Dificuldade #01), a interface `VirtualBox Host-Only Ethernet Adapter #2` foi criada com **`DHCP: Disabled`** por padrão, e a VM Metasploitable 2 não possuía um endereço IPv4 estático configurado na faixa `192.168.72.0/24`.

### Próximos Passos / Soluções Possíveis
- **Opção A (via DHCP do VirtualBox):** Habilitar o servidor DHCP para o adaptador `VirtualBox Host-Only Ethernet Adapter #2` no VirtualBox (ex.: faixa `192.168.72.100` a `192.168.72.200`, máscara `255.255.255.0`) e renovar o IP na VM (`sudo dhclient eth0` ou reinício da interface/VM).
- **Opção B (IP estático na VM):** Configurar um IP fixo na faixa `192.168.72.0/24` em `/etc/network/interfaces` na VM Metasploitable 2 e reiniciar o serviço de rede.

### Comando de Verificação
```bash
ip a
```
