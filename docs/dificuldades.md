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
- **Status:** Resolvido

### Sintoma
Ao executar `ip a` dentro da máquina virtual Metasploitable 2, a interface `eth0` apresentava apenas um endereço IPv6 *link-local* (`fe80::...`), sem atribuição de endereço IPv4 na faixa `192.168.72.0/24`.

### Causa Raiz
Conforme confirmado na saída do comando `VBoxManage list hostonlyifs` (Dificuldade #01), a interface `VirtualBox Host-Only Ethernet Adapter #2` foi criada com **`DHCP: Disabled`** por padrão, e a VM Metasploitable 2 não possuía um endereço IPv4 estático configurado na faixa `192.168.72.0/24`.

### Solução Aplicada
1. No **Oracle VirtualBox Gerenciador**, em **Redes Exclusivas de Hospedeiro (Host-only)** → `VirtualBox Host-Only Ethernet Adapter #2` → aba **Servidor DHCP**, foi marcada a opção **Habilitar Servidor** com os seguintes parâmetros:
   - **Endereço do Servidor:** `192.168.72.2`
   - **Máscara do Servidor:** `255.255.255.0`
   - **Faixa Inferior de Endereçamento:** `192.168.72.3`
   - **Faixa Superior de Endereçamento:** `192.168.72.254`
2. Após aplicar a configuração e atualizar/reiniciar a interface de rede na VM Metasploitable 2, a interface `eth0` recebeu automaticamente o endereço **`192.168.72.4/24`**.

### Comando e Evidências
```bash
ip a
```

Saída confirmada na interface `eth0`:
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast qlen 1000
    inet 192.168.72.4/24 brd 192.168.72.255 scope global eth0
```

![Configuração do servidor DHCP na rede Host-Only do VirtualBox](../images/01-virtualbox-hostonly-dhcp.png)

![Metasploitable 2 com endereço IPv4 192.168.72.4/24 na interface eth0](../images/02-metasploitable-ip.png)

---

## Dificuldade #03 — Falsos positivos (`[SUCCESS]`) e `WARNING: Invalid method` ao testar formulário web (DVWA) com módulo `http` no Medusa

- **Data:** 2026-12-17
- **Ambiente:** Kali Linux (`Medusa v2.3`) contra DVWA em `http://192.168.72.4/dvwa/login.php`
- **Status:** Diagnosticado

### Sintoma
Ao executar a validação contra o formulário web do DVWA utilizando o módulo `http` com opções de formulário (`PAGE`, `FORM` e `FAIL`), o Medusa v2.3 exibiu repetidamente:

```text
WARNING: Invalid method: PAGE.
WARNING: Invalid method: FORM.
WARNING: Invalid method: FAIL=Login failed.
```

Logo após os avisos, todas as combinações de usuário e senha retornaram `[SUCCESS]`, caracterizando **falsos positivos generalizados**.

### Causa Raiz
No **Medusa v2.3**, o módulo **`http`** destina-se à autenticação HTTP via cabeçalho (*Basic / Digest / NTLM*) e não suporta parâmetros de formulário HTML (`PAGE`, `FORM`, `FAIL`). Ao rejeitar os parâmetros inválidos e receber resposta HTTP `200 OK` padrão do servidor Apache, a ferramenta interpretou todas as tentativas como autenticação bem-sucedida.

### Ação / Verificação Recomendada
1. Consultar a documentação embutida dos módulos diretamente na ferramenta para validar os parâmetros aceitos na versão instalada:
   ```bash
   medusa -M http -q
   medusa -M web-form -q
   ```
2. Utilizar o módulo apropriado para formulários HTML (`web-form`) ou validar manualmente o comportamento de redirecionamento (`302 Found` → `200 OK`) e cookies de sessão (`PHPSESSID`, `security=high`) antes de confiar na saída automatizada.

### Evidência

![Avisos de método inválido e falsos positivos no módulo http do Medusa v2.3](../images/12-dvwa-medusa-http-invalid-method.jpg)
