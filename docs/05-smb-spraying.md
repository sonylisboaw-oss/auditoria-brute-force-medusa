# 05 — Password spraying em SMB

## Conceito
Password spraying testa uma senha de baixa variedade contra varios nomes de usuario. Isso difere da forca bruta tradicional, que costuma testar muitas senhas contra uma conta. O objetivo e entender como esse padrao pode contornar politicas de bloqueio simplistas.

## Reconhecimento
No alvo Metasploitable 2:
```bash
nmap -sV -p 139,445 192.168.56.20
```
A enumeracao de usuarios depende da configuracao e da versao do Samba. Use somente contas descartaveis criadas ou fornecidas para este laboratorio. Nao enumere usuarios em redes externas.

## Verificacao do modulo Medusa
```bash
medusa -d
medusa -M smbnt -q
```
Confirme na ajuda se o modulo esta disponivel e quais opcoes sua versao aceita.

## Exercicio de escopo minimo
O arquivo `wordlists/senha-spraying-lab.txt` contem uma unica senha ficticia de demonstracao. Edite `wordlists/usuarios-lab.txt` para incluir somente contas descartaveis do seu laboratorio. Nunca reutilize senhas pessoais.

Modelo, somente para o Metasploitable 2 isolado:
```bash
medusa -h 192.168.56.20 -M smbnt -U wordlists/usuarios-lab.txt -P wordlists/senha-spraying-lab.txt -t 1
```
Verifique a sintaxe antes da execucao. Mantenha uma tarefa paralela e uma senha de teste. Se o modulo nao existir, registre a limitacao; nao redirecione o teste a outro alvo.

## Registro
- Contas descartaveis usadas (nao inclua senhas): [PREENCHER]
- Modulo SMB disponivel: [SIM/NAO]
- Servico/porta observada: [PREENCHER]
- Resultado real: [PREENCHER]
- Evidencia: `evidencias/05-smb.png`

## Mitigacoes
MFA, senhas unicas, monitoramento de falhas agregadas por origem e por multiplas contas, alertas comportamentais, segmentacao de rede, firewall, desativacao de SMBv1 e revisao de contas inativas.
