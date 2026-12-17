# Diário de Troubleshooting — Laboratório de Cibersegurança

Este documento registra os problemas técnicos encontrados durante a montagem e execução do laboratório no VirtualBox, detalhando sintomas, causa raiz, solução aplicada e comandos de referência.

---

## Dificuldade #01 — Erro `E_FAIL (0x80004005)` ao criar rede Host-Only no VirtualBox

- **Data:** 2026-12-17
- **Ambiente:** Windows (Host) + Oracle VirtualBox
- **Status:** Resolvido

### Sintoma
Ao tentar criar uma nova interface de rede **Host-Only** no gerenciador de redes do VirtualBox, a operação falhava com o erro:

```text
E_FAIL (0x80004005)
```

### Causa Raiz
O driver de adaptador de rede Host-Only do VirtualBox (`VBoxNetAdp6.inf`) não estava corretamente registrado no sistema operacional Windows.

### Solução Aplicada
1. Foram encerrados todos os processos ativos do VirtualBox no Windows.
2. O driver `VBoxNetAdp6.inf` foi registrado manualmente utilizando o utilitário nativo `pnputil` (em terminal com privilégios de administrador).
3. Após o registro do driver, o adaptador **`VirtualBox Host-Only Ethernet Adapter #2`** foi criado com sucesso, configurado na sub-rede **`192.168.72.1/24`**.

### Comando de Referência
```powershell
pnputil /add-driver "C:\Program Files\Oracle\VirtualBox\drivers\network\netadp6\VBoxNetAdp6.inf" /install
```

*(Ajuste o caminho caso o VirtualBox esteja instalado em outro diretório.)*

---

## Dificuldade #02 — Metasploitable 2 sem endereço IPv4 na interface `eth0`

- **Data:** 2026-12-17
- **Ambiente:** VM Metasploitable 2 conectada ao adaptador `VirtualBox Host-Only Ethernet Adapter #2`
- **Status:** Em análise / Pendente de aplicação da correção

### Sintoma
Ao executar `ip a` dentro da máquina virtual Metasploitable 2, a interface `eth0` apresentava apenas um endereço IPv6 *link-local* (`fe80::...`), sem atribuição de endereço IPv4 na faixa `192.168.72.0/24`.

### Causa Raiz
O servidor **DHCP** da placa `VirtualBox Host-Only Ethernet Adapter #2` estava desativado no VirtualBox (ou a interface da VM não possuía um endereço IPv4 estático configurado manualmente).

### Próximos Passos / Soluções Possíveis
- **Opção A (via DHCP do VirtualBox):** Habilitar o servidor DHCP para o adaptador `VirtualBox Host-Only Ethernet Adapter #2` no VirtualBox (ex.: faixa `192.168.72.100` a `192.168.72.200`, máscara `255.255.255.0`) e renovar o IP na VM (`sudo dhclient eth0` ou reinício da interface/VM).
- **Opção B (IP estático na VM):** Configurar um IP fixo na faixa `192.168.72.0/24` em `/etc/network/interfaces` na VM Metasploitable 2 e reiniciar o serviço de rede.

### Comando de Verificação
```bash
ip a
```
