# Arquitetura do Laboratório Isolado

Para garantir que os testes de força bruta ocorram de forma segura e ética, todo o experimento deve ser isolado em uma rede privada local (sem roteamento para a internet ou para a rede corporativa/residencial).

## Topologia de Rede

```mermaid
flowchart LR
    K["Kali Linux (Atacante)\nRede Host-Only / Interna\nEx.: 192.168.56.101"] -->|Tráfego SSH / FTP / HTTP\nApenas no lab| T["Alvo Controlado\n(Metasploitable 2 / DVWA / Ubuntu Lab)\nEx.: 192.168.56.102"]
    T -->|Logs de Autenticação| L["/var/log/auth.log\n/var/log/vsftpd.log"]
```

## Requisitos Recomendados
| Componente | Papel | Configuração de Rede |
| --- | --- | --- |
| **Kali Linux** | Máquina atacante com Medusa instalado | Adaptador *Host-Only* ou *Internal Network* |
| **Alvo de Laboratório** | VM vulnerável de teste (ex.: Metasploitable 2 ou Ubuntu com serviço de teste) | Mesmo adaptador *Host-Only* ou *Internal Network* |
| **Hypervisor** | VirtualBox, VMware ou ambiente Docker local isolado | Sem *Port Forwarding* exposto para redes externas |

## Boas Práticas de Segurança do Lab
- Criar um *snapshot* limpo das máquinas antes de iniciar os testes.
- Desativar adaptadores em modo *Bridge* durante a simulação.
- Utilizar usuários e senhas fictícios criados exclusivamente para o laboratório.
