# 04 — Avaliacao de formulario web no DVWA

DVWA (Damn Vulnerable Web Application) e uma aplicacao intencionalmente vulneravel para treinamento. Mantenha-a somente no laboratorio, sem exposicao a internet.

## Procedimento
1. Instale/execute DVWA em VM ou container dentro do ambiente isolado.
2. Acesse pelo navegador do Kali usando o endereco local da instalacao.
3. Use uma conta descartavel do laboratorio.
4. Em **DVWA Security**, selecione **Low** para observar o comportamento didatico.
5. Abra **Brute Force** e observe campos, parametros, cookies, tokens e respostas.
6. Faça poucas tentativas manuais usando somente credenciais ficticias do laboratorio.
7. Repita em **Medium** e **High**, se disponiveis, e compare as protecoes.

## Medusa e formularios
A disponibilidade de modulos HTTP/form varia por versao. Primeiro liste os modulos:
```bash
medusa -d
```
Consulte a ajuda do modulo HTTP/form que realmente estiver instalado. Os nomes de campos, tokens CSRF, cookies e respostas podem mudar entre versoes do DVWA; portanto, nao copie parametros de um tutorial sem conferir sua propria instalacao.

Se sua versao do Medusa nao tiver modulo compativel, documente a limitacao e faça a observacao manual do fluxo no navegador. Nao declare que Medusa automatizou o formulario se isso nao aconteceu.

## Observacoes
- Existe limite de tentativas ou atraso progressivo?
- A aplicacao bloqueia conta ou origem?
- A resposta revela se o usuario existe?
- Ha token CSRF ou outro controle antiautomacao?
- As falhas ficam registradas?

## Registro
- Versao do DVWA: [PREENCHER]
- Nivel de seguranca: [PREENCHER]
- Metodo realmente utilizado: [PREENCHER]
- Comportamento observado: [PREENCHER]
- Evidencia: `evidencias/04-dvwa.png`

Oculte senhas, cookies, tokens e dados pessoais nas capturas.
