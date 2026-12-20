# Auditoria de autenticacao em laboratorio — Kali Linux, Medusa, Nmap e DVWA

**Projeto educacional da DIO.** Laboratorio autorizado, isolado e composto por maquinas virtuais intencionalmente vulneraveis.

> **Transparencia:** este repositorio entrega a estrutura, explicacoes, wordlists didaticas, modelos de comandos e roteiro de analise. Os resultados tecnicos e capturas de tela devem ser preenchidos depois da execucao real. Nenhum resultado ou evidencia foi inventado.

## Objetivos
- Preparar Kali Linux e Metasploitable 2 em rede isolada.
- Identificar servicos com Nmap.
- Estudar tentativas controladas de autenticacao FTP e SMB com Medusa.
- Avaliar o formulario de autenticacao do DVWA.
- Registrar observacoes e propor mitigacoes.

## Topologia sugerida

| VM | Funcao | IP de exemplo |
|---|---|---|
| Kali Linux | auditoria | `192.168.56.10/24` |
| Metasploitable 2 | alvo de laboratorio | `192.168.56.20/24` |
| DVWA | aplicacao web vulneravel | IP local da VM/contêiner |

Use **Host-only** no VirtualBox, com as VMs no mesmo adaptador. Nao use modo Bridge e nao exponha os servicos a internet ou a rede domestica. Confira a faixa Host-only do VirtualBox antes de escolher os IPs de exemplo.

## Estrutura
```text
.
├── README.md
├── docs/
│   ├── 01-laboratorio.md
│   ├── 02-reconhecimento.md
│   ├── 03-ftp-medusa.md
│   ├── 04-dvwa-web.md
│   ├── 05-smb-spraying.md
│   └── 06-mitigacoes-e-conclusao.md
├── wordlists/
│   ├── usuarios-lab.txt
│   ├── senhas-lab.txt
│   └── senha-spraying-lab.txt
└── evidencias/
    └── README.md
```

## Roteiro
1. Configure e valide a rede (`docs/01-laboratorio.md`).
2. Identifique os servicos (`docs/02-reconhecimento.md`).
3. Faça o exercicio FTP (`docs/03-ftp-medusa.md`).
4. Avalie o DVWA (`docs/04-dvwa-web.md`).
5. Estude o cenario SMB (`docs/05-smb-spraying.md`).
6. Complete a analise e conclusao (`docs/06-mitigacoes-e-conclusao.md`).

## Como apresentar
Preencha os campos `[PREENCHER]` com dados reais, inclua capturas sem senhas, cookies ou tokens, e atualize a secao de resultados. Um teste sem sucesso de autenticacao tambem e um resultado valido.

## Seguranca e etica
Execute somente no seu laboratorio e em sistemas para os quais tenha autorizacao explicita. As listas fornecidas sao pequenas e exclusivamente didaticas. Nao use credenciais pessoais, vazadas ou reutilizadas.
