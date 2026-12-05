# Fatura da família

Painel da fatura do cartão de crédito, publicado no GitHub Pages.

O conteúdo é **criptografado no navegador com [StatiCrypt](https://github.com/robinmoisson/staticrypt)**
(AES-256 + PBKDF2). Este repositório só contém o HTML cifrado: sem a senha não há
como ler os valores. A senha **não** está aqui.

## Estrutura

| Caminho | O que é |
|---|---|
| `index.html` | Fatura mais recente |
| `AAAA-MM/index.html` | Arquivo de cada mês |
| `tools/staticrypt-template.html` | Tela de senha em português (sem dados) |

## Publicar um mês novo

1. Gerar o painel em texto aberto **fora do repositório** (ex.: `../fatura-src/index.html`).
2. Criptografar com a mesma senha e o mesmo salt (assim o "Lembrar neste aparelho" continua valendo):

   ```bash
   npx staticrypt@3.5.4 ../fatura-src/index.html -p "<senha>" -d out --short --remember 60 \
     -t tools/staticrypt-template.html \
     --template-title "Fatura do cartão" --template-placeholder "Senha" --template-button "Abrir" \
     --template-remember "Lembrar neste aparelho (60 dias)" --template-error "Senha incorreta" \
     --template-color-primary "#00a86b" --template-color-secondary "#04140d"
   ```

3. Copiar `out/index.html` para `AAAA-MM/index.html` e para `index.html`, commitar e dar push.

Antes do push, conferir que nenhum valor aparece em texto aberto:
`grep -c "Hortifruti" index.html` deve dar `0`.
