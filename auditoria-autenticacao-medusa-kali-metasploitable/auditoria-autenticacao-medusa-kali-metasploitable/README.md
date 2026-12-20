# Auditoria de Autenticação FTP com Medusa e Análise de Login no DVWA

Projeto prático desenvolvido em ambiente virtualizado controlado para estudar reconhecimento de rede, auditoria de autenticação FTP com **Medusa** e análise de controles de autenticação web no **DVWA (Damn Vulnerable Web App v1.0.7)** utilizando **Kali Linux** e **Metasploitable 2**.

> **Aviso de uso ético:** Todos os testes foram executados exclusivamente em laboratório local isolado em rede *Host-Only*, com fins educacionais e de análise defensiva.

---

## Configuração do Ambiente

O laboratório foi estruturado no **Oracle VirtualBox** com as máquinas virtuais abaixo:

* **Máquina atacante / auditoria:** Kali Linux (`kali-linux-2026.3-virtualbox-amd64`)
* **Máquina alvo:** Metasploitable 2 (Ubuntu 32-bit, 1024 MB de RAM)
* **Isolamento de rede:** Adaptador configurado em modo *Host-Only* (*Placa de rede exclusiva de hospedeiro*, `VirtualBox Host-Only Ethernet Adapter`)

![Ambiente no VirtualBox](images/01-ambiente-virtualbox.png)

---

## Configuração e Validação da Rede

A interface `eth0` do **Metasploitable 2** foi verificada via `ifconfig`, confirmando o endereço IP `192.168.56.102` na sub-rede `192.168.56.0/24` (máscara `255.255.255.0`).

![IP do Metasploitable 2](images/02-metasploitable-ip.png)

A comunicação entre o **Kali Linux** (origem) e o **Metasploitable 2** (`192.168.56.102`, destino) foi validada com o comando `ping -c 4 192.168.56.102`, registrando 4 pacotes transmitidos, 4 recebidos e `0%` de perda de pacotes.

![Teste de conectividade com ping](images/03-conectividade-kali-metasploitable.jpg)

---

## Experimento 1: Auditoria de Autenticação FTP com Medusa

* **Objetivo:** Avaliar a segurança da autenticação FTP utilizando uma lista controlada de senhas (`wordlists/senhas-ftp.txt`).
* **Ambiente:** Kali Linux e Metasploitable 2 em rede *Host-Only* (`192.168.56.102`).
* **Ferramenta:** Medusa (`v2.3`).
* **Procedimento:** Execução de `medusa -h 192.168.56.102 -u msfadmin -P senhas-ftp.txt -M ftp -t 1 -f` com 3 senhas na wordlist (`teste123`, `senha123` e `msfadmin`).
* **Resultado:** O Medusa testou as credenciais sequencialmente e identificou a combinação válida `msfadmin` / `msfadmin` (`[SUCCESS]`) na terceira tentativa.
* **Conclusão:** O experimento evidenciou como credenciais padrão ou previsíveis são rapidamente identificadas quando não há bloqueio ou atraso efetivo contra tentativas repetidas.

![Auditoria FTP com Medusa](images/04-teste-ftp-medusa.png)

---

## Experimento 2: Segurança de Autenticação Web no DVWA

Na aplicação **DVWA v1.0.7** (`http://192.168.56.102/dvwa/`), foi analisado o módulo **Brute Force** e seu código-fonte (`Brute Force Source`):

* **Comportamento e resposta:** A captura exibe a tela *Vulnerability: Brute Force* com a mensagem de área protegida para `admin` ao fundo e a visualização do código-fonte PHP (`$_GET['Login']`, leitura de `username` e `password`, aplicação de `md5()` na senha e consulta à tabela `users`).
* **Diferença entre sucesso e falha no código observado:** Em caso de correspondência na tabela `users`, a aplicação exibe a mensagem de boas-vindas da área protegida; em caso de falha, o código aplica `sleep(3);` e retorna `"Username and/or password incorrect."`.
* **Riscos identificados:** Senhas fracas ou previsíveis e ausência de mecanismos robustos de bloqueio progressivo, MFA ou detecção de anomalias aumentam o risco de comprometimento de contas.

![Autenticação no DVWA](images/05-teste-autenticacao-dvwa.png)

![Código-fonte Brute Force do DVWA](images/06-dvwa-controles-autenticacao.png)

---

## Limitações do Experimento

* A wordlist utilizada (`senhas-ftp.txt`) contém apenas **3 senhas** (`teste123`, `senha123`, `msfadmin`); encontrar uma credencial nela não representa um ataque de força bruta exaustivo em um espaço de senhas amplo.
* **Testes automatizados no DVWA e ataques em SMB não foram executados** neste ciclo, mantendo a documentação fiel apenas ao que foi efetivamente realizado e registrado.
* O ambiente testado é um laboratório educacional propositalmente vulnerável (*Metasploitable 2* e *DVWA v1.0.7*), não refletindo diretamente sistemas de produção endurecidos.

---

## Recomendações de Mitigação

1. **Política de senhas fortes:** Exigir senhas longas, complexas e únicas, eliminando credenciais padrão ou previsíveis (`msfadmin`, `senha123`, `teste123`).
2. **Limitação de tentativas e bloqueio/atraso:** Implementar *rate limiting*, bloqueio temporário ou desafios adicionais (como CAPTCHA e MFA) após falhas sucessivas de autenticação.
3. **Armazenamento seguro de credenciais e monitoramento:** Utilizar algoritmos modernos de hash para senhas (evitando MD5 simples), proteger canais de autenticação e monitorar logs de falhas de login para resposta rápida a incidentes.
