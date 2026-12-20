# Contramedidas e Hardening contra Ataques de Brute Force

Simular um ataque de força bruta só cumpre seu papel educacional quando acompanhado das práticas de defesa e verificação pós-mitigação.

---

## 1. Endurecimento do OpenSSH (`/etc/ssh/sshd_config`)
Principais ajustes recomendados em servidores Linux:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
```

Após editar, valide a sintaxe e reinicie o serviço:

```bash
sudo sshd -t && sudo systemctl restart ssh
```

> Desabilitar `PasswordAuthentication` e exigir chaves SSH elimina praticamente a superfície para brute force de senha no SSH.

---

## 2. Proteção Automatizada com Fail2ban
O **Fail2ban** monitora arquivos de log (como `/var/log/auth.log`) e bloqueia temporariamente IPs que ultrapassam um limite de falhas de autenticação.

Exemplo de configuração em `/etc/fail2ban/jail.local`:

```ini
[sshd]
enabled = true
port    = ssh
filter  = sshd
logpath = /var/log/auth.log
maxretry = 3
findtime = 600
bantime  = 3600
```

Comandos úteis de verificação no laboratório:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

---

## 3. Outras Defesas Essenciais
- **Autenticação Multifator (MFA):** Exigir segundo fator impede acesso mesmo diante de senhas comprometidas.
- **Política de Senhas Fortes:** Senhas longas (frases-senha), únicas e verificadas contra bases vazadas.
- **Rate Limiting / WAF:** Em aplicações web (como formulários de login HTTP), limitar requisições por IP/conta e implementar atrasos progressivos (*backoff*) ou bloqueio temporário.
- **Monitoramento e Alertas:** Centralizar logs (SIEM) e alertar picos anômalos de falhas de login.
