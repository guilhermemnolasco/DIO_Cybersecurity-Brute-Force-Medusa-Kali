# Wordlists de Laboratório

Esta pasta contém listas **pequenas e sintéticas** (`lab-users.txt` e `lab-passwords.txt`) criadas exclusivamente para validar o funcionamento do Medusa em ambiente de laboratório sem gerar tráfego excessivo.

## Wordlists no Kali Linux
No Kali Linux, você também encontra listas padrão do sistema em:
- `/usr/share/wordlists/`
- `/usr/share/wordlists/metasploit/`
- `/usr/share/wordlists/rockyou.txt.gz` (descompactável localmente, **não** versionar arquivos grandes neste repositório; o `.gitignore` já bloqueia `rockyou*` e `*.dic`).

## Uso com o Medusa
```bash
medusa -h <IP_DO_ALVO> -U wordlists/lab-users.txt -P wordlists/lab-passwords.txt -M ssh -t 4 -f
```
