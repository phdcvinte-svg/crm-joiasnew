# Caixa Joia

Painel financeiro simples para vendedoras de semijoias MEI: caixa, lucro, impostos, fornecedores, pagamentos (maquininha, Point Tap, link e Pix), assistente de IA e relatório em PDF.

Funciona no celular (iPhone e Android) e no computador. É um site comum, sem etapa de build: a Vercel publica a pasta como ela está.

## O que tem na pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | O painel inteiro (telas, cálculos, gráficos, PDF) |
| `api/assistente.js` | Função da Vercel que conversa com a IA. A chave fica só no servidor |
| `vercel.json` | Configuração da Vercel (cabeçalhos de segurança e tempo da função) |
| `vendor/jspdf.umd.min.js` | Gerador de PDF, já incluído (funciona sem CDN) |
| `manifest.webmanifest`, `sw.js`, `icon*.png`, `icon.svg` | Para instalar como app no celular e abrir sem internet |
| `.env.example` | Lista das variáveis de ambiente que você vai cadastrar |

## Como colocar no ar

### Opção A: pelo GitHub (a mais fácil de manter)

1. Crie um repositório novo no GitHub e envie todos os arquivos desta pasta.
2. Entre em https://vercel.com, clique em **Add New > Project** e escolha o repositório.
3. Em **Framework Preset**, deixe **Other**. Não precisa preencher Build Command nem Output Directory.
4. Antes de clicar em **Deploy**, abra **Environment Variables** e cadastre (veja a seção abaixo).
5. Clique em **Deploy**. Em cerca de um minuto você recebe o endereço `https://seu-projeto.vercel.app`.

### Opção B: pelo terminal (sem GitHub)

```bash
npm i -g vercel
cd caixa-joia
vercel          # primeira vez: responda as perguntas (pode aceitar os padrões)
vercel --prod   # publica a versão final
```

Depois cadastre as variáveis (próxima seção) e rode `vercel --prod` de novo.

## Variáveis de ambiente (para o assistente de IA)

Em **Project > Settings > Environment Variables**:

| Nome | Obrigatória | O que colocar |
|---|---|---|
| `ANTHROPIC_API_KEY` | Sim, para o assistente | Sua chave, criada em https://console.anthropic.com |
| `ACCESS_CODE` | Muito recomendada | Uma senha que você inventa (ex.: `joia2026forte`) |
| `ANTHROPIC_MODEL` | Não | Padrão: `claude-sonnet-5-5` |

Depois de cadastrar ou mudar uma variável, faça um novo deploy (**Deployments > ... > Redeploy**).

**Por que o `ACCESS_CODE` importa:** sem ele, qualquer pessoa que descobrir o endereço do site pode usar o assistente e gastar o seu crédito da API. Com ele, o app pede o código uma vez (fica guardado no aparelho). Sem a chave cadastrada, o painel inteiro continua funcionando e só o assistente avisa que não foi configurado.

## Como os dados são salvos

- Os números ficam **no navegador do aparelho** (`localStorage`). Fechar o app ou atualizar a página não perde nada.
- Limpar os dados do navegador, trocar de aparelho ou abrir em outro navegador começa do zero.
- Para isso existe o **Backup** (menu **Relatório > Backup dos dados**): baixe o arquivo `.json` de vez em quando e restaure em outro aparelho.
- Não existe banco de dados na nuvem nesta versão. Se quiser que os dados sigam a conta em vários aparelhos, o próximo passo é ligar um banco (por exemplo Supabase) e uma tela de login.

## Instalar como app no celular

- **iPhone (Safari):** abrir o site > botão Compartilhar > **Adicionar à Tela de Início**.
- **Android (Chrome):** menu de três pontos > **Instalar app** (ou Adicionar à tela inicial).

## Testar no seu computador

- Só o painel (sem assistente): `npx serve .` e abrir o endereço mostrado.
- Painel + assistente: `vercel dev` (pede login na Vercel). Crie um arquivo `.env.local` com as mesmas variáveis de `.env.example`.

## Ajustes que você vai querer fazer

- **Valores padrão:** o DAS (R$ 82,05), o limite do MEI (R$ 81.000) e as taxas de maquininha, Point Tap e link são exemplos. Troque em **Ajustes da loja** e em **Pagamentos** pelos valores do seu contrato.
- **Dados de exemplo:** na primeira vez o painel abre com uma loja de exemplo. O botão **Começar do zero** apaga os exemplos.
- **Domínio próprio:** na Vercel, **Settings > Domains**.
- **Atualizar o site:** edite o `index.html`, envie para o GitHub (ou rode `vercel --prod`) e a Vercel publica a nova versão.

## Segurança em poucas linhas

- Nunca coloque a chave da API dentro do `index.html` nem em arquivos enviados ao GitHub. Use só as variáveis de ambiente.
- O arquivo `.gitignore` já impede o envio de `.env`.
- Cada pergunta ao assistente gasta um pouco do seu crédito da Anthropic. Acompanhe o uso no console deles.
