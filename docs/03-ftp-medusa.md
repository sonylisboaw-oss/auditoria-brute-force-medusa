# 03 — Auditoria controlada de FTP com Medusa

## Conceito
Forca bruta testa varias combinacoes de credenciais. Em uma auditoria autorizada, uma lista pequena e controlada permite demonstrar o risco com carga reduzida.

## Verificacao do modulo
No Kali:
```bash
medusa -d
medusa -M ftp -q
```
Consulte `man medusa` e a ajuda do modulo: as opcoes podem variar entre versoes.

## Exercicio limitado
Confirme primeiro que o Nmap identificou FTP no alvo. Execute apenas contra a VM Metasploitable 2 isolada, usando as listas didaticas deste repositorio:
```bash
medusa -h 192.168.56.20 -M ftp -U wordlists/usuarios-lab.txt -P wordlists/senhas-lab.txt -t 1 -f
```

- `-h`: host de laboratorio.
- `-M ftp`: modulo FTP.
- `-U` e `-P`: arquivos de usuarios e senhas.
- `-t 1`: uma tarefa paralela.
- `-f`: interrompe apos encontrar uma credencial valida, se suportado.

Valide a sintaxe com a ajuda da sua versao antes de executar. Nao aumente a concorrencia nem amplie a lista.

## Registro dos resultados reais
- IP e porta: [PREENCHER]
- Quantidade de usuarios testados: [PREENCHER]
- Quantidade de senhas testadas: [PREENCHER]
- Resultado observado: [PREENCHER]
- Evidencia: `evidencias/03-ftp-medusa.png`

Nao publique senhas validas. Se nenhuma combinacao funcionar, registre esse resultado sem tentar apresentar o teste como bem-sucedido.

## Mitigacao
Prefira SFTP/FTPS conforme o caso, remova contas padrao/anonimas desnecessarias, restrinja acesso por firewall e monitore falhas de autenticacao.
