# 06 — Mitigacoes e conclusao

## Controles recomendados

| Risco observado | Mitigacao |
|---|---|
| Tentativas repetidas de senha | Rate limiting, atraso progressivo, deteccao e alertas |
| Password spraying | Correlacionar falhas entre varias contas e origens |
| Senhas fracas/reutilizadas | MFA, senhas unicas e bloqueio de senhas comuns |
| FTP sem protecao adequada | Preferir SFTP/FTPS e restringir acesso |
| SMB exposto | Firewall, segmentacao, menor privilegio e SMBv1 desativado |
| Formulario web vulneravel | Validacao no servidor, protecao CSRF, rate limiting e logs |
| Contas padrao/inativas | Remover ou desabilitar contas desnecessarias |

Bloqueio de conta isoladamente pode ser abusado para causar indisponibilidade. Combine controles de taxa, deteccao, MFA e politicas de bloqueio cuidadosamente.

## Conclusao — preencher apos os testes

Neste projeto foi preparado um laboratorio isolado para estudar autenticacao em FTP, aplicacao web e SMB. O reconhecimento identificou: [PREENCHER COM RESULTADOS DO NMAP].

No cenario FTP, foi observado: [PREENCHER]. No DVWA, o comportamento nos niveis testados foi: [PREENCHER]. No SMB, o resultado do exercicio limitado foi: [PREENCHER].

A principal aprendizagem foi: [PREENCHER]. As medidas de mitigacao prioritarias para este laboratorio seriam: [PREENCHER].

## Checklist final
- [ ] Rede isolada e conectividade validada.
- [ ] IPs e versoes registrados.
- [ ] Nmap executado e resultado salvo.
- [ ] Teste FTP documentado (ou limitacao explicada).
- [ ] DVWA avaliado e metodo real descrito.
- [ ] SMB avaliado (ou limitacao explicada).
- [ ] Capturas revisadas para remover segredos.
- [ ] Conclusao preenchida com resultados reais.
- [ ] README revisado antes da publicacao.
