# Laboratório de Cibersegurança — Testes de Autenticação e Mitigações (Desafio DIO)

> [!CAUTION]
> **Aviso Legal e Educacional**
> Este repositório tem finalidade estritamente educacional e documenta atividades realizadas exclusivamente em um **ambiente local isolado** (máquinas virtuais em rede *Host-Only* no VirtualBox, sem acesso externo). Todos os testes de validação de credenciais e análise de serviços foram conduzidos contra sistemas intencionalmente vulneráveis sob controle próprio. Nunca execute testes de segurança em redes ou sistemas sem autorização expressa.

---

## 1. Visão Geral do Projeto

Projeto prático desenvolvido para o desafio da **DIO**, com foco em:

- Provisionamento e isolamento de laboratório local de segurança ofensiva e defensiva.
- Avaliação de resistência de autenticação em serviços de rede (FTP, SMB) e aplicações web de teste (DVWA).
- Registro estruturado de incidentes de configuração (*troubleshooting*) e evidências técnicas.
- Definição de contramedidas e controles defensivos recomendados.

### Objetivos de Aprendizagem
- Compreender riscos relacionados a credenciais fracas em diferentes serviços (FTP, Web/DVWA e SMB).
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente estritamente controlado.
- Documentar processos técnicos, validações e resolução de problemas de forma clara e reproduzível.
- Reconhecer vulnerabilidades comuns de autenticação e propor medidas eficazes de mitigação.
- Utilizar o GitHub como portfólio técnico de cibersegurança.

### Estrutura do Repositório

```text
.
├── README.md              # Documentação principal do laboratório
├── docs/
│   └── dificuldades.md    # Diário detalhado de troubleshooting
├── images/                # Capturas de tela numeradas sequencialmente (ex.: 01-virtualbox-hostonly-dhcp.png)
├── wordlists/             # Listas de teste controladas utilizadas no laboratório
└── .gitignore             # Regras para ignorar logs pesados e arquivos temporários
```

---

## 2. Topologia do Ambiente Isolado

O laboratório utiliza o **Oracle VirtualBox** com rede isolada no modo **Host-Only**, garantindo que todo o tráfego permaneça restrito às máquinas virtuais locais.

| Componente | Função no Laboratório | Interface / Rede | Endereço IP |
| :--- | :--- | :--- | :--- |
| Host (Windows) | Hypervisor (VirtualBox) | `VirtualBox Host-Only Ethernet Adapter #2` | `192.168.72.1/24` |
| DHCP VirtualBox | Distribuição automática de IPs na Host-Only | Servidor DHCP (`192.168.72.3` – `192.168.72.254`) | `192.168.72.2/24` |
| Metasploitable 2 | Alvo vulnerável (FTP, SMB, DVWA) | `eth0` (Host-Only `#2`) | `192.168.72.4/24` |
| Kali Linux | Estação de análise e testes | Host-Only (`#2`) | `192.168.72.0/24` (via DHCP) |

---

## 3. Etapas do Laboratório

As seções abaixo são preenchidas incrementalmente conforme cada fase é concluída e validada com evidências em `images/`.

### 3.1 Configuração de Rede, Conectividade e Reconhecimento ✅

1. **Criação da rede Host-Only e habilitação do DHCP no VirtualBox:**  
   Após registrar o driver `VBoxNetAdp6.inf` (ver [Dificuldade #01](docs/dificuldades.md#dificuldade-01--erro-e_fail-0x80004005-ao-criar-rede-host-only-no-virtualbox)), foi configurada a interface `VirtualBox Host-Only Ethernet Adapter #2` (`192.168.72.1/24`) com o servidor DHCP habilitado (`192.168.72.2`, faixa de `192.168.72.3` a `192.168.72.254`).

   ![Configuração da rede Host-Only e servidor DHCP no VirtualBox](images/01-virtualbox-hostonly-dhcp.png)

2. **Validação de endereço IPv4 no Metasploitable 2:**  
   Com o DHCP ativo, a interface `eth0` da VM Metasploitable 2 obteve o IPv4 **`192.168.72.4/24`**, confirmado com o comando:

   ```bash
   ip a
   ```

   ![Interface eth0 do Metasploitable 2 com IPv4 192.168.72.4/24](images/02-metasploitable-ip.png)

3. **Teste de conectividade do Kali Linux para o Metasploitable 2:**  
   A comunicação entre as VMs na rede isolada Host-Only foi confirmada com `0%` de perda de pacotes (`3/3` pacotes recebidos, latência média `0.509 ms`):

   ```bash
   ping -c 3 192.168.72.4
   ```

   ![Teste de conectividade ping do Kali Linux para o Metasploitable 2](images/03-kali-ping-metasploitable.jpg)

4. **Reconhecimento de portas e serviços ativos com Nmap:**  
   A varredura direcionada às portas dos serviços do laboratório confirmou que todos os alvos de estudo estão ativos no host `192.168.72.4`:

   ```bash
   nmap -sV -p 21,22,80,445,139 192.168.72.4
   ```

   | Porta | Estado | Serviço | Versão Identificada | Escopo no Laboratório |
   | :--- | :--- | :--- | :--- | :--- |
   | `21/tcp` | `open` | `ftp` | `vsftpd 2.3.4` | Etapa 3.2 (FTP) |
   | `22/tcp` | `open` | `ssh` | `OpenSSH 4.7p1 Debian 8ubuntu1` | Referência |
   | `80/tcp` | `open` | `http` | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` | Etapa 3.3 (DVWA) |
   | `139/tcp` | `open` | `netbios-ssn` | `Samba smbd 3.X - 4.X` | Etapa 3.4 (SMB) |
   | `445/tcp` | `open` | `netbios-ssn` | `Samba smbd 3.X - 4.X` | Etapa 3.4 (SMB) |

   ![Reconhecimento de portas e serviços no Metasploitable 2 com Nmap](images/04-nmap-servicos-metasploitable.jpg)

### 3.2 Avaliação do Serviço FTP ✅

1. **Validação inicial de conexão e banner do serviço:**  
   Conexão direta ao serviço FTP na porta `21/tcp` (`ftp 192.168.72.4`), confirmando o banner `220 (vsFTPd 2.3.4)` e a resposta de autenticação inválida (`530 Login incorrect.`).

   ![Validação inicial de conexão ao serviço FTP no Metasploitable 2](images/05-ftp-teste-conexao.jpg)

2. **Preparação das listas controladas de teste:**  
   Foram criadas listas enxutas e controladas para o laboratório ([`wordlists/users.txt`](wordlists/users.txt) e [`wordlists/pass.txt`](wordlists/pass.txt)), com um registro por linha utilizando quebra de linha (`\n`):

   ```bash
   echo -e "user\nmsfadmin\nroot" > users.txt
   echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
   ```

   ![Criação e verificação das listas controladas users.txt e pass.txt](images/06-wordlists-ftp.jpg)

3. **Resultado da auditoria de autenticação e validação:**  
   Durante o teste controlado contra o serviço `vsftpd 2.3.4` na VM local (`192.168.72.4`), o serviço aceitou múltiplas tentativas paralelas sem bloqueio ou limitação de taxa (*rate limiting*), confirmando o uso de credencial padrão de laboratório (`msfadmin` / `msfadmin`), posteriormente validada via cliente `ftp` (`230 Login successful.`).

   ![Resultado da auditoria de autenticação no serviço FTP](images/07-ftp-auditoria-medusa.jpg)

   ![Confirmação de acesso autenticado ao serviço FTP no laboratório](images/08-ftp-login-confirmado.jpg)

4. **Observações defensivas (FTP):**  
   - **Substituição de protocolo:** evitar FTP em texto claro e adotar SFTP (SSH) ou FTPS (TLS).
   - **Remoção de credenciais padrão:** alterar senhas padrão de instalação e impor política de senhas fortes.
   - **Controle de taxa e bloqueio:** aplicar limites de tentativas falhas (ex.: Fail2Ban / PAM) e monitorar eventos de falha nos logs do servidor.

### 3.3 Avaliação de Formulário Web (DVWA)
- *Pendente.*

### 3.4 Avaliação de Serviço SMB e Enumeração de Contas
- *Pendente.*

---

## 4. Resumo de Troubleshooting

Os detalhes completos (sintoma, causa raiz, comandos e resolução) estão documentados em [`docs/dificuldades.md`](docs/dificuldades.md).

| # | Problema | Causa Raiz | Status |
| :-: | :--- | :--- | :---: |
| 01 | Erro `E_FAIL (0x80004005)` ao criar rede Host-Only no VirtualBox | Driver `VBoxNetAdp6.inf` ausente no *Driver Store* do Windows (além de adaptador anterior `ROOT\NET\0000` desabilitado); resolvido via `pnputil` (`oem105.inf`) e `VBoxManage hostonlyif create` | Resolvido |
| 02 | Metasploitable 2 sem endereço IPv4 na interface `eth0` | Interface Host-Only `#2` criada com `DHCP: Disabled` por padrão; resolvido habilitando o Servidor DHCP (`192.168.72.2`, faixa `.3`–`.254`), atribuindo `192.168.72.4/24` à VM | Resolvido |

---

## 5. Medidas de Mitigação e Recomendações Defensivas

Para proteger serviços corporativos e aplicações web contra tentativas automatizadas de autenticação, recomenda-se a aplicação de defesa em profundidade:

1. **Políticas de Bloqueio e Limitação de Taxa (*Rate Limiting*):** Configurar bloqueio temporário de contas após falhas consecutivas e ferramentas de prevenção de intrusão baseadas em log (como Fail2Ban ou políticas de WAF).
2. **Autenticação Multifator (MFA):** Exigir um segundo fator de autenticação sempre que possível, reduzindo drasticamente o impacto de credenciais fracas ou reutilizadas.
3. **Política de Senhas Fortes:** Impor comprimento mínimo adequado, bloqueio de senhas comuns/vazadas e eliminação de credenciais padrão de fábrica.
4. **Redução da Superfície de Ataque:** Desabilitar protocolos legados ou sem criptografia (como FTP tradicional) em favor de alternativas seguras (como SFTP com autenticação por chaves), além de restringir o acesso ao SMB apenas a sub-redes confiáveis.
5. **Monitoramento e Detecção:** Centralizar logs de autenticação (SIEM) e criar alertas para picos de falhas de login, múltiplos usuários testados a partir da mesma origem (*password spraying*) ou acessos fora do padrão.
