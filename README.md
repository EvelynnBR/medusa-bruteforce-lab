# 🛡️ Brute Force na Prática com Kali Linux e Medusa

## 💡 O que é esse projeto?

Este repositório documenta meu laboratório prático para o desafio da **DIO**, onde simulei ataques de força bruta e *password spraying* contra serviços reais (FTP, aplicação Web e SMB) usando o **Kali Linux** e o **Medusa**.

Mais do que só rodar ferramenta, o foco foi entender como esses ataques funcionam por baixo dos panos, validar os acessos e mapear o que precisa ser ajustado no servidor para bloquear esse tipo de tentativa.

## 📁 Estrutura do Repositório

```text
desafio-brute-force-medusa-kali/
├── README.md          # Esta documentação
├── wordlists/
│   ├── usuarios.txt   # Lista curta de usuários para teste
│   └── senhas.txt     # Lista curta de senhas comuns
└── images/            # Prints das execuções no terminal
```

## 🖥️ Como montei o ambiente

Para não vazar nenhum tráfego para a rede local, subi duas VMs no **VirtualBox** conversando apenas entre si via rede **Host-Only** (`vboxnet0`):

- **Atacante (Kali Linux):** `192.168.56.101` — onde rodei o reconhecimento com Nmap e os ataques com Medusa.
- **Alvo (Metasploitable 2):** `192.168.56.102` — máquina propositalmente cheia de falhas, já trazendo FTP, Samba e o DVWA prontos para teste.

### Wordlists usadas nos testes

Em vez de usar listas gigantes como a `rockyou.txt` (que demorariam horas sem necessidade para o lab), criei duas listas curtas dentro da pasta `/wordlists`:

- **`wordlists/usuarios.txt`:** `admin`, `user`, `msfadmin`, `service`, `postgres`, `test`, `guest`, `root`
- **`wordlists/senhas.txt`:** `123456`, `password`, `admin`, `msfadmin`, `root`, `12345`, `qwerty`, `service`

## 🔍 1. Reconhecimento inicial

Antes de sair chutando senha, bati um `nmap` rápido no alvo só para confirmar quais portas estavam de pé:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
```

As portas **21 (FTP)**, **80 (Apache/DVWA)** e **139/445 (SMB)** responderam abertas. Caminho livre para os testes.

## ⚔️ 2. Os Ataques

### Cenário 1: Força Bruta no FTP

O FTP clássico não criptografa nada e, sem nenhuma trava de tentativas, aceita requisições sem reclamar. Rodei o Medusa apontando para as duas listas com 4 threads simultâneas:

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

- **O que deu:** Logo apareceu o `[SUCCESS]` para `msfadmin:msfadmin`.
- **Validação:** Conectei direto pelo terminal com `ftp 192.168.56.102`, loguei e listei os diretórios para confirmar.

### Cenário 2: Formulário Web no DVWA

Com o DVWA configurado no nível de segurança **Low**, inspecionei a requisição de login (`http://192.168.56.102/dvwa/login.php`) para pegar os nomes exatos dos campos (`username`, `password` e `Login=Login`) e a mensagem de erro (`Login failed`).

Com isso mapeado, montei o comando usando o módulo `http` do Medusa:

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M http -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m DENY-SIGNAL:"Login failed" -m FORM-DATA:post
```

- **O que deu:** Credencial `admin:password` encontrada.
- **Validação:** Abri o navegador no Kali, entrei no painel do DVWA com o usuário e senha e o acesso foi liberado.

### Cenário 3: Password Spraying no SMB

Testar várias senhas em um mesmo usuário costuma travar a conta rápido em ambientes reais. No **Password Spraying**, a lógica inverte: pegamos uma única senha comum (`-p`) e testamos contra vários usuários de uma vez.

Primeiro, confirmei os usuários disponíveis via SMB:

```bash
enum4linux -U 192.168.56.102
```

Depois, disparei o Medusa testando a senha `msfadmin` contra a lista de usuários:

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -p msfadmin -M smbnt
```

- **O que deu:** Deu match no usuário `msfadmin`.
- **Validação:** Usei o `smbclient -L //192.168.56.102 -U msfadmin` para listar os compartilhamentos da máquina alvo.

## 🛡️ 3. Como evitar isso na vida real?

Rodar esse lab deixa bem claro o quanto configurações padrão são frágeis. Para fechar essas brechas em produção, o básico bem feito já resolve boa parte do problema:

- **Senhas e MFA:** Exigir senhas longas e ativar autenticação em dois fatores (MFA) inutiliza praticamente qualquer ataque automatizado de dicionário.
- **No FTP:** Aposentar o FTP puro e migrar para SFTP (via SSH), além de colocar um Fail2Ban para banir o IP de quem errar a senha 3 ou 5 vezes seguidas.
- **Em Aplicações Web:** Colocar limite de requisições (*Rate Limiting*) na rota de login, adicionar um CAPTCHA após algumas falhas e usar tokens Anti-CSRF.
- **No SMB:** Desativar o SMBv1, travar o acesso às portas `139/445` no firewall apenas para quem realmente precisa na rede interna e ativar política de bloqueio temporário de conta (*Account Lockout*).

## 📚 Links Úteis

- [Documentação Oficial do Kali Linux](https://www.kali.org/docs/)
- [Repositório Oficial do Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA – Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Guia OWASP contra Brute Force](https://community.owasp.org/controls/Blocking_Brute_Force_Attacks)

---

Feito por **Evelyn Bezerra** 🚀

