# Brute Force em SMB com Kali Linux e Medusa — Desafio DIO

> Aviso: Material voltado exclusivamente para estudo de Ethical Hacking e defesa cibernética em ambiente de laboratório isolado.

## Sobre o desafio

Documentação do desafio prático da trilha de Cibersegurança da DIO, focado na lógica de tentativas automatizadas de autenticação contra o protocolo **SMB** utilizando **Kali Linux**, **Medusa** e **Metasploitable 2**.

Além do fluxo técnico (criação de wordlists, execução paralela no SMB e validação de acesso via `smbclient`), o registro também reúne pontos levantados na aula sobre limitações de força bruta em aplicações Web atuais, falsos-positivos e o papel dessas ferramentas frente a MFA e IA.

---

## Fluxo técnico do cenário (SMB)

### 1. Infraestrutura e wordlists
O cenário considera duas máquinas virtuais em rede isolada no VirtualBox (Kali Linux como origem dos testes e Metasploitable 2 como alvo) e duas listas simples na pasta `wordlists/`:
* `wordlists/users.txt`: possíveis utilizadores do sistema (`msfadmin`, `user`, `admin`, `service`).
* `wordlists/passwords.txt`: senhas comuns ou padrão para teste (`msfadmin`, `123456`, `password`, `admin`).

### 2. Ataque paralelo no SMB com Medusa
No Medusa, o módulo `smbnt` permite testar combinações de credenciais de forma paralela contra o serviço SMB do alvo:

```bash
medusa -h <IP_METASPLOITABLE> -U wordlists/users.txt -P wordlists/passwords.txt -M smbnt -t 4
