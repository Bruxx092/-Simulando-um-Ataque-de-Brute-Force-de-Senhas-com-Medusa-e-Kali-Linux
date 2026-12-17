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

As seções abaixo documentam todas as fases executadas e validadas no laboratório, acompanhadas das respectivas evidências em `images/`.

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

   > **Nota:** Posteriormente, o usuário `admin` também foi adicionado ao arquivo [`wordlists/users.txt`](wordlists/users.txt) para reutilização na etapa do DVWA.

   ![Criação e verificação das listas controladas users.txt e pass.txt](images/06-wordlists-ftp.jpg)

3. **Resultado da auditoria de autenticação e validação:**  
   Durante o teste controlado contra o serviço `vsftpd 2.3.4` na VM local (`192.168.72.4`), o serviço aceitou múltiplas tentativas paralelas sem bloqueio ou limitação de taxa (*rate limiting*), confirmando o uso de credencial padrão de laboratório (`msfadmin` / `msfadmin`), posteriormente validada via cliente `ftp` (`230 Login successful.`).

   ![Resultado da auditoria de autenticação no serviço FTP](images/07-ftp-auditoria-medusa.jpg)

   ![Confirmação de acesso autenticado ao serviço FTP no laboratório](images/08-ftp-login-confirmado.jpg)

4. **Observações defensivas (FTP):**  
   - **Substituição de protocolo:** evitar FTP em texto claro e adotar SFTP (SSH) ou FTPS (TLS).
   - **Remoção de credenciais padrão:** alterar senhas padrão de instalação e impor política de senhas fortes.
   - **Controle de taxa e bloqueio:** aplicar limites de tentativas falhas (ex.: Fail2Ban / PAM) e monitorar eventos de falha nos logs do servidor.

### 3.3 Avaliação de Formulário Web (DVWA) ✅

1. **Inspeção das requisições HTTP de autenticação (`http://192.168.72.4/dvwa/login.php`):**  
   Com o DevTools na aba **Network**, foi analisado o fluxo de submissão de login inválido na aplicação web DVWA:
   - **Requisição `POST /dvwa/login.php` (`302 Found`):** envia os dados do formulário (`application/x-www-form-urlencoded`) acompanhados dos cookies de sessão (`PHPSESSID` e `security=high`) e recebe redirecionamento via cabeçalho `Location: login.php`. Os cabeçalhos de resposta também expõem versões do servidor (`Server: Apache/2.2.8 (Ubuntu) DAV/2` e `X-Powered-By: PHP/5.2.4-2ubuntu5.10`).
   - **Requisição `GET /dvwa/login.php` (`200 OK`):** carrega novamente a página de login exibindo a mensagem `Login failed`.
   - **Corpo da requisição (*Payload / Form data*):** confirmados os parâmetros enviados no formulário (`username`, `password` e `Login=Login`), transmitidos em texto claro sobre HTTP.

   ![Inspeção da requisição POST 302 Found no formulário de login do DVWA](images/09-dvwa-headers-post-302.jpg)

   ![Inspeção da requisição GET 200 OK após redirecionamento no DVWA](images/10-dvwa-headers-get-200.jpg)

   ![Inspeção dos campos Form data na aba Payload do DevTools](images/11-dvwa-payload-form-data.png)

2. **Análise de comportamento e falsos positivos com o módulo `http` do Medusa v2.3:**  
   Ao testar o formulário web utilizando o módulo `http` com opções de formulário (`PAGE`, `FORM`, `FAIL`), o Medusa v2.3 emitiu avisos de método inválido (`WARNING: Invalid method`) e retornou `[SUCCESS]` para todas as combinações testadas (falso positivo), evidenciando a necessidade de validar criticamente a saída das ferramentas e consultar a documentação do módulo específico (`medusa -M web-form -q`). Detalhes registrados na [Dificuldade #03](docs/dificuldades.md#dificuldade-03--falsos-positivos-success-e-warning-invalid-method-ao-testar-formulário-web-dvwa-com-módulo-http-no-medusa).

   ![Avisos de método inválido e falsos positivos com módulo http no Medusa v2.3](images/12-dvwa-medusa-http-invalid-method.jpg)

3. **Confirmação de autenticação na aplicação DVWA:**  
   Validado manualmente o acesso autenticado ao painel `http://192.168.72.4/dvwa/index.php` (`You have logged in as 'admin'`, DVWA `v1.0.7`), confirmando a presença de credencial padrão de laboratório (`admin` / `password`), `Security Level: high` e `PHPIDS: disabled`.

   ![Acesso autenticado confirmado no painel do DVWA como admin](images/13-dvwa-login-confirmado.jpg)

4. **Observações defensivas (Aplicações Web / Formulários de Login):**  
   - **Criptografia em trânsito (HTTPS/TLS):** eliminar formulários de autenticação sobre HTTP puro para impedir interceptação de credenciais em texto claro.
   - **Eliminação de credenciais padrão:** remover contas e senhas padrão de instalação e nunca exibir dicas de credenciais na tela de login.
   - **Proteção contra automação e detecção:** aplicar *rate limiting*, atraso progressivo/bloqueio temporário após falhas, proteção anti-CSRF/CAPTCHA, WAF e monitoramento ativo (no ambiente de teste o `PHPIDS` encontrava-se desabilitado).
   - **Hardening de cabeçalhos e sessão:** suprimir cabeçalhos que expõem versões (`Server`, `X-Powered-By`) e configurar cookies de sessão com flags `HttpOnly`, `Secure` e `SameSite`.

### 3.4 Avaliação de Serviço SMB e Enumeração de Contas ✅

1. **Enumeração inicial do serviço SMB com `enum4linux`:**  
   A coleta de informações sobre as portas `139/tcp` e `445/tcp` (`enum4linux -a 192.168.72.4 | tee enum4_output.txt`) revelou múltiplas fragilidades de configuração no servidor `Samba 3.0.20-Debian` (`WORKGROUP` / `METASPLOITABLE`):

   - **Sessão nula (*Null Session*) habilitada:** o servidor aceita conexões sem credenciais (`username ''`, `password ''`), permitindo enumeração sem autenticação prévia.
   - **Exposição da lista de usuários:** contas do sistema e de serviço enumeradas diretamente via SMB/RPC (`msfadmin`, `user`, `service`, `root`, `postgres`, `mysql`, `ftp`, `tomcat55`, entre outras).
   - **Compartilhamentos expostos:** identificados `print$`, `tmp` (`oh noes!`), `opt`, `IPC$` e `ADMIN$`, sendo que `//192.168.72.4/tmp` permite mapeamento e listagem anônimos (`Mapping: OK`, `Listing: OK`).
   - **Política de senhas permissiva:** complexidade desabilitada (`Password Complexity: Disabled`), ausência de histórico (`Password history length: None`), sem expiração (`Maximum password age: Not Set`) e **sem bloqueio de conta por tentativas falhas** (`Account Lockout Threshold: None`).
   - **Enumeração via *RID Cycling*:** permitiu mapear o SID local (`S-1-5-21-1042354039-2475377354-766472396`) e listar usuários e grupos locais/de domínio (faixas `500-550` e `1000-1050`).

   ![Execução do enum4linux confirmando sessão nula e Samba 3.0.20-Debian](images/14-smb-enum4linux-sessao-nula.jpg)

   ![Lista de contas enumeradas via SMB no Metasploitable 2](images/15-smb-enum4linux-usuarios.jpg)

   ![Enumeração de compartilhamentos SMB destacando acesso ao diretório tmp](images/16-smb-enum4linux-compartilhamentos.jpg)

   ![Política de senhas SMB sem complexidade e sem bloqueio de contas](images/17-smb-enum4linux-politica-senhas.jpg)

   ![Enumeração de contas e grupos via RID cycling no enum4linux](images/18-smb-enum4linux-rid-cycling.jpg)

2. **Auditoria de autenticação no serviço SMB:**  
   Com base nos usuários enumerados, foram criadas listas controladas específicas para a etapa SMB ([`wordlists/smb_users.txt`](wordlists/smb_users.txt) e [`wordlists/senhas_spray.txt`](wordlists/senhas_spray.txt)):

   ```bash
   echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
   echo -e "user\nmsfadmin\nservice" > smb_users.txt
   ```

   Na validação controlada contra a VM local (`192.168.72.4`), confirmou-se a ausência de bloqueio de conta ou limitação de taxa (*rate limiting*) no serviço `Samba 3.0.20-Debian`, bem como a permanência da conta padrão de laboratório `msfadmin` com permissão administrativa no compartilhamento `ADMIN$`.

   ![Resultado da auditoria de autenticação no serviço SMB](images/19-smb-auditoria-medusa.jpg)

3. **Validação manual de compartilhamentos com `smbclient`:**  
   A confirmação autenticada com o cliente `smbclient` listou, além dos compartilhamentos públicos já observados (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`), o diretório pessoal `msfadmin` (`Home Directories`), e evidenciou a negociação do protocolo legado **SMB1** para listagem do grupo de trabalho (`WORKGROUP` / `METASPLOITABLE`):

   ```bash
   smbclient -L //192.168.72.4 -U msfadmin
   ```

   ![Listagem autenticada de compartilhamentos SMB via smbclient](images/20-smb-login-confirmado.jpg)

4. **Observações defensivas (SMB):**  
   - **Desativação de protocolos legados e sessão nula:** desabilitar **SMBv1** e bloquear conexões anônimas (*Null Session*), exigindo SMBv3 com assinatura e criptografia de tráfego.
   - **Política de senhas e bloqueio de contas:** remover credenciais padrão, habilitar requisitos de complexidade e configurar limite de tentativas falhas (*Account Lockout*).
   - **Princípio do menor privilégio e segmentação:** restringir o acesso às portas `139/tcp` e `445/tcp` via firewall apenas a sub-redes confiáveis e limitar permissões em compartilhamentos como `tmp` e `ADMIN$`.
   - **Atualização e monitoramento:** manter o serviço Samba atualizado e monitorar eventos de falha de logon para detecção de varreduras em múltiplas contas.

---

## 4. Resumo de Troubleshooting

Os detalhes completos (sintoma, causa raiz, comandos e resolução) estão documentados em [`docs/dificuldades.md`](docs/dificuldades.md).

| # | Problema | Causa Raiz | Status |
| :-: | :--- | :--- | :---: |
| 01 | Erro `E_FAIL (0x80004005)` ao criar rede Host-Only no VirtualBox | Driver `VBoxNetAdp6.inf` ausente no *Driver Store* do Windows (além de adaptador anterior `ROOT\NET\0000` desabilitado); resolvido via `pnputil` (`oem105.inf`) e `VBoxManage hostonlyif create` | Resolvido |
| 02 | Metasploitable 2 sem endereço IPv4 na interface `eth0` | Interface Host-Only `#2` criada com `DHCP: Disabled` por padrão; resolvido habilitando o Servidor DHCP (`192.168.72.2`, faixa `.3`–`.254`), atribuindo `192.168.72.4/24` à VM | Resolvido |
| 03 | Falsos positivos (`[SUCCESS]`) e `WARNING: Invalid method` no DVWA com módulo `http` | Módulo `http` do Medusa v2.3 é voltado para autenticação HTTP de cabeçalho e rejeita opções de formulário (`PAGE`/`FORM`/`FAIL`); requer validação da documentação do módulo `web-form` (`-q`) e atenção a redirecionamentos `302` | Diagnosticado |

---

## 5. Medidas de Mitigação e Recomendações Defensivas

Para proteger serviços corporativos e aplicações web contra tentativas automatizadas de autenticação, recomenda-se a aplicação de defesa em profundidade:

1. **Políticas de Bloqueio e Limitação de Taxa (*Rate Limiting*):** Configurar bloqueio temporário de contas após falhas consecutivas e ferramentas de prevenção de intrusão baseadas em log (como Fail2Ban ou políticas de WAF).
2. **Autenticação Multifator (MFA):** Exigir um segundo fator de autenticação sempre que possível, reduzindo drasticamente o impacto de credenciais fracas ou reutilizadas.
3. **Política de Senhas Fortes:** Impor comprimento mínimo adequado, bloqueio de senhas comuns/vazadas e eliminação de credenciais padrão de fábrica.
4. **Redução da Superfície de Ataque:** Desabilitar protocolos legados ou sem criptografia (como FTP tradicional) em favor de alternativas seguras (como SFTP com autenticação por chaves), além de restringir o acesso ao SMB apenas a sub-redes confiáveis.
5. **Monitoramento e Detecção:** Centralizar logs de autenticação (SIEM) e criar alertas para picos de falhas de login, múltiplos usuários testados a partir da mesma origem (*password spraying*) ou acessos fora do padrão.

---

## 6. Conclusão e Aprendizados

A construção e validação deste laboratório reforçaram pontos fundamentais da prática de cibersegurança:

- **Isolamento e infraestrutura importam:** configurar corretamente a rede *Host-Only* e solucionar falhas reais de driver e DHCP no VirtualBox garantiu um ambiente seguro e reproduzível.
- **Credenciais padrão e ausência de bloqueio ampliam o risco:** em todos os serviços avaliados (FTP, DVWA e SMB), a combinação de senhas fracas/padrão com a falta de *rate limiting* ou *account lockout* possibilitou acesso imediato em segundos.
- **Validação crítica das ferramentas é indispensável:** o comportamento do módulo `http` no Medusa v2.3 frente ao formulário do DVWA demonstrou que resultados automatizados nunca devem ser aceitos sem inspeção manual das requisições e confirmação do acesso.
- **Enumeração guia a defesa:** informações expostas sem autenticação (como sessão nula, lista de usuários e políticas no SMB) mostram exatamente onde priorizar o *hardening* (desativar SMBv1/FTP em texto claro, restringir exposição de rede, aplicar MFA e monitorar logs).
