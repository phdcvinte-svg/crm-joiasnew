# Caixa Joia

Painel financeiro simples para vendedoras de semijoias MEI: caixa, lucro, impostos, fornecedores, pagamentos (maquininha, Point Tap, link e Pix), assistente de IA e relatório em PDF.

Funciona no celular (iPhone e Android) e no computador. É um site comum, sem etapa de build: a Vercel publica a pasta como ela está.

## O que tem na pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | O painel inteiro (telas, cálculos, gráficos, PDF) |
| `api/dados.js` | Banco de dados: guarda e devolve os dados da loja (Redis da Vercel) |
| `api/assistente.js` | Função da Vercel que conversa com a IA. A chave fica só no servidor |
| `vercel.json` | Configuração da Vercel (cabeçalhos de segurança e tempo da função) |
| `manifest.webmanifest`, `sw.js`, `icon*.png`, `icon.svg` | Para instalar como app no celular e abrir sem internet |
| `.env.example` | Lista das variáveis de ambiente que você vai cadastrar |

## Como colocar no ar

> **Atenção:** o `index.html` precisa ficar na **raiz** do projeto (no primeiro nível do repositório). Se ele ficar dentro de uma subpasta, a Vercel mostra **404 NOT_FOUND**. Se isso acontecer, veja "Deu 404?" no fim deste arquivo.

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
| `ACCESS_CODE` | **Sim** (é a senha do painel e protege o banco) | Uma senha que você inventa (ex.: `joia2026forte`) |
| `ANTHROPIC_MODEL` | Não | Padrão: `claude-sonnet-5-5` |

Depois de cadastrar ou mudar uma variável, faça um novo deploy (**Deployments > ... > Redeploy**).

**Por que o `ACCESS_CODE` importa:** ele é a senha do painel. Sem ele o banco não abre, e qualquer pessoa que descobrir o endereço do site poderia usar o assistente e gastar o seu crédito da API. O app pede o código uma vez em cada aparelho. Sem a chave cadastrada, o painel inteiro continua funcionando e só o assistente avisa que não foi configurado.

## Banco de dados (para os dados não zerarem)

Sem banco, os números ficam só no navegador de cada aparelho: o celular e o computador não se enxergam, e limpar os dados do navegador apaga tudo. Com o banco, tudo fica salvo na nuvem e é igual em todos os aparelhos.

**Como ligar (uma vez só, uns 5 minutos):**

1. Na Vercel, abra o seu projeto > aba **Storage** > **Create Database** (ou **Marketplace**) e escolha **Upstash for Redis**. Crie no plano gratuito.
2. Clique em **Connect to Project** e marque o seu projeto (todos os ambientes: Production, Preview e Development).
3. Em **Settings > Environment Variables**, confira que apareceram duas variáveis do Redis: uma terminada em `URL` e outra em `TOKEN` (por exemplo `KV_REST_API_URL` e `KV_REST_API_TOKEN`, ou `UPSTASH_REDIS_REST_URL` e `UPSTASH_REDIS_REST_TOKEN`). O painel reconhece os dois jeitos.
4. Cadastre também o `ACCESS_CODE` (veja a seção acima).
5. Faça **Deployments > ... > Redeploy**.
6. Abra o site. Ele pede o **código de acesso** (uma vez por aparelho). No rodapé do menu deve aparecer **Salvo na nuvem**. No celular, abra o mesmo endereço e digite o mesmo código: os dados são os mesmos.

**Como funciona no dia a dia**

- Cada alteração é salva sozinha na nuvem, em menos de 1 segundo.
- Ao voltar para a aba ou abrir o app, ele busca o que outro aparelho salvou.
- Se dois aparelhos editarem ao mesmo tempo, o painel não apaga nada em silêncio: aparece **"Mudou em outro aparelho. Toque para atualizar"**. Ao tocar, ele carrega a versão da nuvem e guarda uma cópia do que estava no aparelho.
- **Primeira vez:** se o aparelho já tinha dados salvos nele, eles sobem para o banco sozinhos. Se você usou o painel em dois aparelhos antes, abra primeiro o que tem os dados certos.
- Sem internet, o painel abre com a última cópia guardada no aparelho.
- Se o rodapé mostrar **"Sem banco: salvo só neste aparelho"**, o banco ainda não está conectado ou falta o `ACCESS_CODE`. Refaça os passos 1 a 5.
- O **Backup** (menu **Relatório > Backup dos dados**) continua valendo como segurança extra: baixe o arquivo de vez em quando.
- O banco guarda um único documento com todos os dados da loja (cabem milhares de vendas). O plano gratuito do Upstash tem limites de uso, confira no painel deles.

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

## Deu 404 (NOT_FOUND)?

A Vercel só achou a pasta, não o site. Confira nesta ordem:

1. **O `index.html` está na raiz do repositório?** Abra o repositório no GitHub: o arquivo `index.html` deve aparecer logo na primeira tela, ao lado de `vercel.json` e da pasta `api`. Se aparecer só uma pasta (por exemplo `caixa-joia`), envie o conteúdo dela, não a pasta.
2. **Root Directory:** em **Project > Settings > General > Root Directory**, deixe vazio. Se o site estiver numa subpasta, escreva o nome dela ali.
3. **Output Directory e Build Command:** em **Settings > General**, deixe os dois vazios (sem `dist`, `build` ou `public`) e o Framework Preset em **Other**.
4. Depois de mudar qualquer coisa, faça **Deployments > ... > Redeploy**.
