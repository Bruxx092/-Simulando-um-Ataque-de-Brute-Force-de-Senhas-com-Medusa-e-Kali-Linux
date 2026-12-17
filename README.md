# Laboratório de Cibersegurança — Testes de Autenticação e Mitigações (Desafio DIO)

> [!CAUTION]
> **Aviso Legal e Educacional**
> Este repositório tem finalidade estritamente educacional e documenta atividades realizadas exclusivamente em um **ambiente local isolado** (máquinas virtuais em rede *Host-Only* no VirtualBox, sem acesso externo). Todos os testes de validação de credenciais e análise de serviços foram conduzidos contra sistemas intencionalmente vulneráveis sob controle próprio. Nunca execute testes de segurança em redes ou sistemas sem autorização expressa.

---

## 1. Visão Geral do Projeto

Projeto prático desenvolvido para o desafio da **DIO**, com foco em:

- Provisionamento e isolamento de laboratório local de segurança ofensiva e defensiva.
- Avaliação de resistência de autenticação em serviços de rede e aplicações web de teste.
- Registro estruturado de incidentes de configuração (*troubleshooting*) e evidências técnicas.
- Definição de contramedidas e controles defensivos recomendados.

### Estrutura do Repositório

```text
.
├── README.md              # Documentação principal do laboratório
├── docs/
│   └── dificuldades.md    # Diário detalhado de troubleshooting
├── images/                # Capturas de tela numeradas sequencialmente (ex.: 01-configuracao-rede.png)
├── wordlists/             # Listas de teste controladas utilizadas no laboratório
└── .gitignore             # Regras para ignorar logs pesados e arquivos temporários
```

---

## 2. Topologia do Ambiente Isolado

O laboratório utiliza o **Oracle VirtualBox** com rede isolada no modo **Host-Only**, garantindo que todo o tráfego permaneça restrito às máquinas virtuais locais.

| Componente | Função no Laboratório | Interface / Rede | Endereço IP |
| :--- | :--- | :--- | :--- |
| Host (Windows) | Hypervisor (VirtualBox) | `VirtualBox Host-Only Ethernet Adapter #2` | `192.168.72.1/24` |
| Kali Linux | Estação de análise e testes | Host-Only (`#2`) | *A definir na etapa de rede* |
| Metasploitable 2 | Alvo vulnerável (FTP, SMB, DVWA) | Host-Only (`#2`) | *A definir na etapa de rede* |

---

## 3. Etapas do Laboratório

As seções abaixo serão preenchidas incrementalmente conforme cada fase for concluída e validada com evidências em `images/`.

### 3.1 Configuração de Rede e Conectividade
- *Em andamento — aguardando definição de endereçamento IPv4 e validação de conectividade entre as VMs.*

### 3.2 Avaliação do Serviço FTP
- *Pendente.*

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
| 02 | Metasploitable 2 sem endereço IPv4 na interface `eth0` | Interface Host-Only `#2` criada com `DHCP: Disabled` por padrão e ausência de IPv4 estático na VM | Em análise |

---

## 5. Medidas de Mitigação e Recomendações Defensivas

Para proteger serviços corporativos e aplicações web contra tentativas automatizadas de autenticação, recomenda-se a aplicação de defesa em profundidade:

1. **Políticas de Bloqueio e Limitação de Taxa (*Rate Limiting*):** Configurar bloqueio temporário de contas após falhas consecutivas e ferramentas de prevenção de intrusão baseadas em log (como Fail2Ban ou políticas de WAF).
2. **Autenticação Multifator (MFA):** Exigir um segundo fator de autenticação sempre que possível, reduzindo drasticamente o impacto de credenciais fracas ou reutilizadas.
3. **Política de Senhas Fortes:** Impor comprimento mínimo adequado, bloqueio de senhas comuns/vazadas e eliminação de credenciais padrão de fábrica.
4. **Redução da Superfície de Ataque:** Desabilitar protocolos legados ou sem criptografia (como FTP tradicional) em favor de alternativas seguras (como SFTP com autenticação por chaves), além de restringir o acesso ao SMB apenas a sub-redes confiáveis.
5. **Monitoramento e Detecção:** Centralizar logs de autenticação (SIEM) e criar alertas para picos de falhas de login, múltiplos usuários testados a partir da mesma origem (*password spraying*) ou acessos fora do padrão.
