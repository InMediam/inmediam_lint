# Contribuindo para o `@inmediam/lint`

Obrigado pelo interesse em contribuir! Este documento explica tudo o que você
precisa para colocar suas mudanças no projeto — desde a configuração do ambiente
até o merge do PR e a publicação no npm.

## Índice

- [Visão geral do repositório](#visão-geral-do-repositório)
- [Configurando localmente](#configurando-localmente)
- [Estratégia de branches](#estratégia-de-branches)
- [Fazendo mudanças](#fazendo-mudanças)
- [Escrevendo um changeset](#escrevendo-um-changeset)
- [Abrindo um Pull Request](#abrindo-um-pull-request)
- [Processo de revisão](#processo-de-revisão)
- [Processo de release](#processo-de-release)
- [Testando uma versão de teste](#testando-uma-versão-de-teste)
- [Convenções de commit](#convenções-de-commit)
- [Reportando bugs](#reportando-bugs)
- [Sugerindo melhorias](#sugerindo-melhorias)

---

## Visão geral do repositório

Este é um **pacote único** (não é monorepo) que distribui a configuração de
ESLint padrão da Inmediam (flat config, ESLint 9+). Os arquivos de config são
`.mjs` publicados diretamente — não há etapa de build.

```
inmediam_lint/
├── base.mjs              # Config base (export padrão e ./base)
├── node.mjs              # Config para Node.js (./node)
├── react.mjs             # Config para React (./react)
├── eslint.config.mjs     # Config usada para lintar este próprio repositório
├── .changeset/           # Changesets pendentes (criados por quem contribui, consumidos pela CI)
├── .github/
│   └── workflows/
│       ├── release.yml   # Abre o PR "chore: version packages" e publica no merge dele
│       └── preview.yml   # Publica uma versão de teste do PR (label `preview`)
├── README.md
└── package.json
```

---

## Configurando localmente

**Requisitos:** Node.js 18+ e npm 9+ (recomendado npm 11.5.1+ para publicar
localmente via Trusted Publishing).

1. Faça fork e clone o repositório

```bash
git clone https://github.com/<seu-usuario>/lint.git
cd lint
```

2. Instale as dependências

```bash
npm install
```

3. Rode o lint do próprio projeto

```bash
npm run lint
```

---

## Estratégia de branches

Sempre crie uma branch a partir da `main` atualizada:

```bash
git checkout main
git pull origin main
git checkout -b feat/minha-mudanca
```

Use os seguintes prefixos para nomear branches:

| Prefixo | Use para |
|---------|----------|
| `feat/` | Novas regras ou configurações |
| `fix/` | Correções de bugs |
| `refactor/` | Refatoração sem mudança de comportamento |
| `docs/` | Mudanças apenas de documentação |
| `chore/` | Manutenção, dependências, config |

Exemplos: `feat/regra-import-sort`, `fix/react-hooks-override`, `docs/atualiza-readme`.

---

## Fazendo mudanças

As configurações ficam nos arquivos `.mjs` da raiz:

- **Base:** `base.mjs` — regras compartilhadas por todos os ambientes
- **Node:** `node.mjs` — regras específicas de Node.js
- **React:** `react.mjs` — regras específicas de React

Ao alterar qualquer config, rode `npm run lint` para garantir que o próprio
repositório continua passando, e teste o efeito da mudança em um projeto real
sempre que possível.

---

## Escrevendo um changeset

Todo PR que altera o pacote publicado deve incluir um changeset. Um changeset é
um arquivo curto que descreve o que mudou e qual tipo de bump de versão ele
exige. É isso que dispara o processo automatizado de release.

Rode a partir da raiz do repositório:

```bash
npm run changeset
```

Siga os prompts interativos:

1. **Selecione o pacote afetado** — `@inmediam/lint`
2. **Escolha o tipo de bump:**
   - `patch` — correções de bug, ajustes internos, sem mudança de regras visível
   - `minor` — novas regras ou configs, retrocompatível
   - `major` — mudanças que quebram configs existentes (ex.: regra que passa de
     `warn` para `error`, ou remoção de um export)
3. **Escreva um resumo curto** — ele aparecerá no `CHANGELOG.md`. Descreva o que
   mudou da perspectiva de quem consome a config.

**Bons resumos de changeset:**
```
Adiciona ordenação de imports com simple-import-sort no config base
Corrige override de react-hooks que não aplicava em arquivos .tsx
Eleva no-unused-vars de warn para error (breaking)
```

**Evite:**
```
mudanças
arruma coisas
update
```

Commite o arquivo gerado em `.changeset/` junto com as suas mudanças de código.

> PRs sem changeset não disparam um release. Isso é aceitável para mudanças
> `docs/` ou `chore/`, mas é obrigatório para qualquer alteração que afete o
> pacote publicado `@inmediam/lint`.

---

## Abrindo um Pull Request

1. Faça push da sua branch para o GitHub

```bash
git push origin feat/minha-mudanca
```

2. Abra um Pull Request contra a `main` no GitHub.

3. Preencha a descrição do PR com:
   - **O que mudou** e por quê
   - O número da **issue** relacionada, se houver (ex.: `Closes #42`)

4. Garanta que o arquivo de changeset está incluído no diff do PR (`.changeset/*.md`).

5. Precisa testar a regra num projeto antes da aprovação? Publique uma
   [versão de teste](#testando-uma-versão-de-teste).

---

## Processo de revisão

- Um mantenedor revisará seu PR e pode solicitar mudanças.
- A CI roda automaticamente e deve passar antes do merge.
- Após aprovado, um mantenedor faz o merge na `main`.
- O processo de release roda automaticamente após o merge (veja abaixo).

---

## Processo de release

Os releases são automatizados, e nada é commitado na branch do seu PR:

1. Depois que um PR é mergeado na `main`, a **GitHub Action de Release**
   (`.github/workflows/release.yml`) detecta os changesets em `.changeset/` e
   abre (ou atualiza) um PR automático chamado **`chore: version packages`**,
   que sobe a versão no `package.json`, atualiza o `CHANGELOG.md` e sincroniza o
   `package-lock.json`. Vários PRs mergeados se juntam nesse mesmo PR, numa
   versão só.
2. Quando esse PR **`chore: version packages`** é mergeado, a Action roda
   novamente, não há mais changesets pendentes, e ela executa
   `changeset publish`, **publicando a nova versão na `latest` via Trusted
   Publishing (OIDC)**, com provenance e sem token armazenado.

Não suba versões, não edite o changelog e não rode `npm run version-packages`
localmente: isso consome o changeset antes de ele chegar à `main` e quebra a
versão de teste do PR.

Depois de publicado, atualize os projetos que usam o pacote
(`inmediam_front`, `inmediam_clientes`, `vistoriador`, `inmediam_chat`) com
`npm i -D @inmediam/lint@latest`, seguindo o fluxo normal de cada projeto, e
troque qualquer versão de teste (`-preview-`) ainda em uso.

> **Configuração (feita por mantenedor):** em
> `npmjs.com → @inmediam/lint → Settings → Trusted Publishing` ficam dois
> cadastros (provider GitHub Actions, organização `InMediam`, repositório
> `inmediam_lint`): `release.yml` e `preview.yml`, este com "Allow npm
> dist-tag". No repositório, marque "Allow GitHub Actions to create and approve
> pull requests" em `Settings → Actions → General`: sem isso o Release não
> consegue abrir o `chore: version packages`.

---

## Testando uma versão de teste

O merge na `main` nunca publica na `latest` sozinho (veja [Processo de release](#processo-de-release)). Para testar a mudança num projeto **antes** da aprovação do PR, publique uma versão de teste do PR no npm. Nada é publicado sem pedido, então um PR ainda em andamento fica quieto.

**Para pedir uma versão de teste, adicione o label `preview` ao PR.** O workflow **Preview** (`.github/workflows/preview.yml`) então:

1. Monta o PR **mergeado com a branch base**, ou seja, o que entraria depois do merge
2. Aplica os changesets pendentes como uma versão de teste numerada por PR: `2.1.0-preview-8.1`, depois `2.1.0-preview-8.2` no push seguinte, e assim por diante
3. Publica no npm na dist-tag **`preview-<número do PR>`**, nunca na `latest`
4. Comenta no PR a versão publicada e como instalar

Enquanto o label estiver no PR, cada push publica uma nova versão de teste. Para usar num projeto:

```bash
npm i -D @inmediam/lint@preview-8            # última versão de teste do PR #8 (rode de novo após novos pushes)
npm i -D @inmediam/lint@2.1.0-preview-8.2   # uma versão de teste específica
npm i -D @inmediam/lint@latest                # volta para a versão publicada
```

Nunca leve uma versão de teste para a branch de produção de um projeto.

**Tirar o label, mergear ou fechar o PR remove a tag `preview-<número>`.** As versões de teste continuam no registry, mas só são instaladas pelo número exato.

> - Sem changeset no PR, o workflow comenta que não há nada a publicar. Rode `npm run changeset`, faça push e a versão sai em seguida.
> - PR com conflito não dispara o workflow (limitação do GitHub). Resolva o conflito e faça push.
> - Uma varredura diária remove as tags de PRs fechados que tenham escapado (por exemplo, fechados com conflito). Também dá para rodá-la à mão na aba Actions (**Preview → Run workflow**).
> - **PRs empilhados funcionam.** Para `main` ← `branch_1` ← `branch_2`, a versão de teste do PR da `branch_2` é a `branch_2` mergeada na `branch_1`: a pilha inteira.
> - PRs de fork nunca geram versão de teste: o workflow só publica branches deste repositório.
> - O comentário do PR guarda o contador numa linha oculta `preview-count`. Não edite.

---

## Convenções de commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/). Cada
mensagem de commit deve seguir o formato:

```
<tipo>(<escopo>): <descrição curta>
```

**Tipos:**

| Tipo | Quando usar |
|------|-------------|
| `feat` | Nova regra ou configuração |
| `fix` | Correção de bug |
| `refactor` | Mudança de código sem alterar comportamento |
| `docs` | Apenas documentação |
| `chore` | Build, tooling, config ou dependências |

**Exemplos:**

```
feat(base): adiciona simple-import-sort ao config base
fix(react): corrige override de react-hooks em arquivos .tsx
docs(readme): atualiza instruções de instalação
chore(deps): atualiza typescript-eslint para v8
```

Mantenha a linha de assunto com menos de 72 caracteres.

---

## Reportando bugs

Abra uma [Issue no GitHub](https://github.com/inmediam/lint/issues/new) e inclua:

- Um título claro descrevendo o problema
- A versão de `@inmediam/lint` e do `eslint` que você está usando
- Passos para reproduzir
- Comportamento esperado vs. comportamento atual
- Uma reprodução mínima, se possível

---

## Sugerindo melhorias

Abra uma [Issue no GitHub](https://github.com/inmediam/lint/issues/new) com a
label `enhancement` e inclua:

- A descrição do problema que você quer resolver
- Como seria a solução proposta
- Quaisquer alternativas que você considerou
