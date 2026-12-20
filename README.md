# DIO Cybersecurity — Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático do bootcamp **DIO Cybersecurity** focado em compreender como ataques de força bruta e dicionário funcionam na prática usando **Medusa** no **Kali Linux**, como identificá-los nos registros do sistema e como implementar defesas eficazes.

> **Aviso Ético e Legal:** Todo o conteúdo deste repositório tem finalidade estritamente educacional. Os testes devem ser executados **exclusivamente** em ambientes de laboratório isolados e sob sua própria autorização (ex.: máquinas virtuais locais em rede *Host-Only* ou *Internal Network*).

================================================================================================================================================================================================

## Comentários pessoais sobre o projeto (somente este tópico escrito por mim)
- Estrutura e arquivos criados via agente Antigravity.
- Após inicialização das VMs, solicitei ao Antigravity que verificasse as configurações de cada uma e confirmasse se a conexão entre Kali e Metasploit funcionava. O agente executou algumas mudanças e, possivelmente, fechou as portas de conexão (estão como 'filtered').
- Listas de usuários e senhas criadas manualmente no Kali conforme orientação da instrutora.
- Comandos echo, nmap, medusa, enum4linux, smbclient, executados conforme orientação da instrutora, porém sem alcançar o msf (metasploit framework).
- Imagens salvas em `images/`
- Outputs salvos em `docs/`
- Comandos salvos em `docs/medusa-walkthrough.md` item 5
- Pincipais formas de combate às vulnerabilidades encontradas: limitar tentativas de acesso por IP; utilizar senhas fortes (primordial); utilizar conexão segura para criptografar as senhas (https); utilizar chaves de acesso (como .perm); realizar auditoria de segurança periodicamente, e, atualmente, aplicar agentes de IA para potencializar nosso trabalho de combate a vulnerabilidades e varreduras.

================================================================================================================================================================================================

## Objetivos de Aprendizagem
- Compreender a mecânica de ataques de força bruta (*brute force*) e ataques baseados em dicionário contra serviços de autenticação (SSH, FTP, formulários HTTP).
- Configurar um laboratório isolado entre **Kali Linux** (atacante) e um alvo vulnerável controlado (ex.: Metasploitable 2, DVWA ou serviço local de laboratório).
- Utilizar o **Medusa** de forma controlada para validar credenciais fracas em ambiente de teste.
- Analisar evidências e *logs* de autenticação gerados durante as tentativas de acesso.
- Aplicar contramedidas defensivas: políticas de senha forte, bloqueio temporário de contas, *rate limiting*, autenticação por chave, MFA e **Fail2ban**.

---

## Estrutura do Repositório

```text
DIO_Cybersecurity-Brute-Force-Medusa-Kali/
├── README.md
├── .gitignore
├── docs/
│   ├── lab-architecture.md     # Topologia isolada e requisitos das VMs
│   └── medusa-walkthrough.md   # Guia de uso do Medusa, análise de logs e template de evidências
├── lab/
│   └── README.md               # Preparação do ambiente de laboratório (Kali + alvo)
├── wordlists/
│   ├── README.md               # Orientações sobre wordlists para laboratório
│   ├── lab-users.txt           # Lista sintética de usuários de teste
│   └── lab-passwords.txt       # Lista sintética de senhas de teste
└── defenses/
    └── README.md               # Guia de hardening, Fail2ban, SSH e mitigação
```

---

## Fluxo do Experimento
1. **Preparação do Laboratório:** Subir o Kali Linux e a máquina-alvo em uma rede isolada sem acesso externo ([docs/lab-architecture.md](docs/lab-architecture.md)).
2. **Descoberta do Serviço:** Confirmar conectividade e portas abertas no alvo dentro do laboratório ([lab/README.md](lab/README.md)).
3. **Simulação Controlada:** Executar o Medusa contra o serviço de teste utilizando uma *wordlist* reduzida de laboratório ([docs/medusa-walkthrough.md](docs/medusa-walkthrough.md)).
4. **Análise de Logs:** Inspecionar os registros no alvo (ex.: `/var/log/auth.log`) para observar o padrão das tentativas falhas e bem-sucedidas.
5. **Hardening e Revalidação:** Aplicar bloqueios e políticas defensivas ([defenses/README.md](defenses/README.md)) e repetir o teste para comprovar a mitigação.

---

## Tecnologias e Ferramentas
- **Kali Linux**
- **Medusa** (ferramenta paralela de auditoria de autenticação)
- **VirtualBox / VMware** (ou **Docker** para laboratório local isolado)
- **OpenSSH / vsftpd / DVWA** (serviços-alvo em ambiente controlado)
- **Fail2ban** (prevenção de intrusão baseada em *logs*)

---

## Referências
- [Medusa GitHub / Documentação](https://github.com/jmk-foofus/medusa)
- [OWASP — Brute Force Attack](https://owasp.org/www-community/attacks/Brute_force_attack)
- [Fail2ban Documentation](https://www.fail2ban.org/)
