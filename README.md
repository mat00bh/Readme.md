# Auditoria de Autenticação com Kali Linux e Medusa

## Sobre o projeto

Projeto prático desenvolvido durante o Bootcamp Santander Cibersegurança do Zero à Prática, na DIO.

O objetivo é estudar e simular ataques de força bruta e Password Spraying em um ambiente controlado, utilizando Kali Linux, Medusa e máquinas vulneráveis.

## Objetivos

- Compreender ataques de força bruta.
- Conhecer ferramentas de auditoria de autenticação.
- Simular ataques em serviços FTP, Web e SMB.
- Identificar vulnerabilidades e propor medidas de mitigação.
- Documentar os resultados e aprendizados.

## Ferramentas e ambiente

- VirtualBox
- Kali Linux
- Metasploitable 2
- DVWA
- Medusa
- Nmap
- smbclient

## Cenários do projeto

1. Ataque de força bruta em FTP.
2. Testes automatizados em formulário Web utilizando DVWA.
3. Enumeração SMB e Password Spraying.

## Resultados

Os resultados, comandos utilizados e evidências serão documentados conforme a execução dos testes.

## Medidas de mitigação

Serão apresentadas recomendações para fortalecer mecanismos de autenticação e reduzir os riscos identificados.

## Aviso

Todos os testes foram realizados exclusivamente em ambiente virtual isolado.


## 1. Teste de Força Bruta em FTP

### Objetivo

Simular um ataque de força bruta contra o serviço FTP da máquina Metasploitable 2, utilizando a ferramenta Medusa no Kali Linux.

O teste foi realizado em ambiente virtual isolado, com o objetivo de identificar credenciais fracas e compreender os riscos associados à autenticação insegura.

### Identificação do serviço

- Máquina de destino: Metasploitable 2
- Endereço IP: `192.168.56.3`
- Serviço: FTP
- Porta: `21`
- Ferramenta de reconhecimento: Nmap

### Criação da Wordlist

Foi criada uma pequena lista de senhas comuns para realizar a simulação.

Arquivo utilizado: `wordlists/senhas-lab.txt`

Conteúdo:

```text
123456
admin123
msfadmin
```

### Execução com Medusa

Comando utilizado:

```bash
medusa -h 192.168.56.3 -u msfadmin -P ~/projeto-medusa/wordlists/senhas-lab.txt -M ftp -t 1 -f
```

**Parâmetros utilizados:**

- `-h`: endereço IP do alvo.
- `-u`: usuário utilizado no teste.
- `-P`: caminho da wordlist.
- `-M`: módulo FTP.
- `-t 1`: uma tarefa simultânea.
- `-f`: interrompe a execução após encontrar uma credencial válida.

### Resultado obtido

A ferramenta Medusa identificou uma combinação de credenciais válida.

- Usuário: `msfadmin`
- Senha: `msfadmin`
- Resultado: SUCCESS

O resultado demonstrou que uma senha fraca e previsível pode permitir acesso não autorizado a um serviço FTP.

### Evidência

![Resultado do teste de força bruta FTP](evidencias/ftp-medusa-sucesso.png)

### Análise e recomendações

O teste demonstrou a importância de proteger serviços de autenticação contra tentativas automatizadas.

Medidas recomendadas:

- Utilizar senhas fortes e exclusivas.
- Implementar limitação de tentativas de autenticação.
- Monitorar tentativas de login malsucedidas.
- Desabilitar serviços FTP quando desnecessários.
- Priorizar protocolos seguros, como SFTP.

**Conclusão:** A atividade permitiu compreender na prática como ferramentas de auditoria podem identificar credenciais vulneráveis e auxiliar na avaliação da segurança de serviços de rede.
