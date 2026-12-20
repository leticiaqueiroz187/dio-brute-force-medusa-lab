cat << 'EOF' > README.md
# Simulação de Ataques de Força Bruta com Kali Linux e Medusa (Visão Purple Team)

Projeto prático desenvolvido para o desafio de cibersegurança da DIO, simulando ataques controlados de força bruta e *password spraying* em ambiente isolado (Metasploitable 2 / DVWA), com foco no protocolo **SMB**, validação via `smbclient` e medidas defensivas de mitigação.

> **Aviso Ético:** Todos os testes e comandos documentados aqui destinam-se exclusivamente a laboratórios locais isolados (rede *Host-Only*), com fins estritamente educacionais.

## Estrutura do Repositório
- `wordlists/`: Listas enxutas de usuários e senhas para simulação controlada.
- `scripts/`: Espaço reservado para automações de reconhecimento (ex.: `run_recon.sh`).
- `images/`: Capturas de tela das execuções e validações.

## Metodologia e Comandos

### 1. Reconhecimento (Nmap)
```bash
nmap -sV -p 21,80,139,445 <IP_ALVO>