# Minhas Finanças

App pessoal de controle financeiro: renda do concurso e do trabalho autônomo, contas bancárias, cartões com parcelas e faturas, contas fixas e variáveis, reservas e cofrinhos.

- Não tem servidor nem login. Os dados ficam **só no aparelho**, no armazenamento do navegador.
- Funciona sem internet depois da primeira vez que você abre.
- Pode ser instalado no celular como um aplicativo.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `manifest.webmanifest` | Nome, ícone e cores usados quando o app é instalado |
| `sw.js` | Faz o app abrir sem internet |
| `icons/` | Ícones do app |
| `.nojekyll` | Faz o GitHub Pages publicar os arquivos como estão |

## Publicar no GitHub Pages (grátis)

1. Crie uma conta em https://github.com, se ainda não tiver.
2. Crie um repositório novo, por exemplo `financas`. Pode ser **público**: o código não leva nenhum dado seu.
3. Envie estes arquivos para o repositório (Add file › Upload files), mantendo a pasta `icons/`.
4. Vá em **Settings › Pages**. Em "Source", escolha **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`, e clique em Save.
5. Depois de um ou dois minutos, o app fica no ar em `https://SEU-USUARIO.github.io/financas/`.

> Atenção: um repositório **privado** só publica no Pages em planos pagos do GitHub. No plano grátis, use um repositório público. Isso é seguro aqui, porque seus números nunca são enviados ao GitHub.

## Instalar no celular

- **iPhone (Safari):** abra o endereço, toque em Compartilhar › **Adicionar à Tela de Início**.
- **Android (Chrome):** abra o endereço, toque no menu ⋮ › **Instalar app** (ou "Adicionar à tela inicial").

Use sempre o app pelo ícone instalado. No iPhone, um site que **não** foi instalado pode ter os dados apagados pelo Safari depois de alguns dias sem uso. Já o app instalado não tem esse problema.

## Seus dados

- Cada aparelho tem os seus próprios dados. Para passar os dados de um aparelho para outro, use **Mais › Baixar backup** em um e **Restaurar de arquivo** no outro.
- Baixe um backup toda semana. O app avisa quando o último tem mais de 7 dias.
- Limpar os dados do navegador ou desinstalar o app apaga os lançamentos. Nesse caso, restaure pelo backup.

## Atualizar o app

Substitua o `index.html` no repositório e aumente a versão na primeira linha de código do `sw.js` (`financas-v1` → `financas-v2`). Seus dados não são apagados.
