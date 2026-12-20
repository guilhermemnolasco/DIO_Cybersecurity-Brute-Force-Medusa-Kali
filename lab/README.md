# Preparação do Ambiente de Laboratório

Este guia descreve como preparar o ambiente isolado para os testes com **Medusa** no **Kali Linux**.

## Opção 1: VirtualBox / VMware (Kali Linux + Metasploitable 2)
1. Importe a VM do **Kali Linux** e a VM **Metasploitable 2** (ou uma VM Ubuntu Server criada apenas para o laboratório).
2. Configure ambas as VMs na mesma rede **Host-Only** ou **Internal Network** para isolar o tráfego da rede externa.
3. Verifique o IP de cada máquina com `ip addr`.
4. No Kali Linux, confirme se o Medusa está instalado:
   ```bash
   medusa -V
   ```
   Caso não esteja instalado:
   ```bash
   sudo apt update && sudo apt install -y medusa
   ```

## Opção 2: Checklist Antes de Iniciar os Testes
- [ ] Ambas as máquinas estão em rede isolada (*Host-Only* / *Internal Network*).
- [ ] O serviço-alvo (ex.: SSH na porta 22 ou FTP na porta 21) está ativo apenas dentro do laboratório.
- [ ] As *wordlists* de teste em `wordlists/` são pequenas e sintéticas para validar o fluxo rapidamente.
- [ ] O arquivo de log do alvo (`/var/log/auth.log` ou equivalente) está acessível para monitoramento em tempo real.
