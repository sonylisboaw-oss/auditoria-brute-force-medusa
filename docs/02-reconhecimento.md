# 02 — Reconhecimento com Nmap

O Nmap identifica portas e tenta reconhecer os servicos. Execute somente contra o Metasploitable 2 do laboratorio.

Confirme o endereco com `ip -4 addr` e teste conectividade. Depois execute:
```bash
nmap -sV -p 21,80,139,445 192.168.56.20
```

- `-sV`: tenta identificar versoes dos servicos.
- `-p`: limita a varredura as portas selecionadas.
- 21: FTP; 80: HTTP; 139 e 445: servicos relacionados a SMB/NetBIOS.

Salve a saida real, por exemplo:
```bash
nmap -sV -p 21,80,139,445 192.168.56.20 -oN evidencias/nmap.txt
```

| Porta | Servico/versao observada | Estado |
|---|---|---|
| 21 | [PREENCHER] | [PREENCHER] |
| 80 | [PREENCHER] | [PREENCHER] |
| 139 | [PREENCHER] | [PREENCHER] |
| 445 | [PREENCHER] | [PREENCHER] |

Nao assuma que uma porta esta aberta: use somente o resultado coletado. Evidencia visual: `evidencias/02-nmap.png`.
