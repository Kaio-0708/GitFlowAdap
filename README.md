# Git Flow Adaptado por Equipes e User Stories

## Visão Geral

Este projeto utiliza uma estratégia de Git Flow adaptada para equipes multidisciplinares. O objetivo é permitir que diferentes times trabalhem simultaneamente em suas funcionalidades, mantendo um fluxo organizado de desenvolvimento, integração, validação e entrega.

A estrutura de branches segue o modelo abaixo:

```text
main
│
└── Sis-Int
    │
    ├── Plat
    │   └── Plat-Dev
    │       ├── us-0001
    │       ├── us-0002
    │       └── ...
    │
    ├── DT
    │   └── DT-Dev
    │       ├── us-0003
    │       └── ...
    │
    ├── MA
    │   └── MA-Dev
    │       ├── us-0004
    │       └── ...
    │
    └── VV
        └── VV-Dev
            ├── us-0005
            └── ...
```

---

# Objetivo da Estrutura

A estratégia foi criada para que:

- Todas as equipes trabalhem simultaneamente.
- Cada equipe possua autonomia para desenvolver suas funcionalidades.
- As User Stories sejam isoladas em branches específicas.
- A integração ocorra de forma gradual e controlada.
- Apenas funcionalidades validadas cheguem à branch principal.
- O versionamento do sistema seja organizado através de tags.

---

# Estrutura das Branches

| Branch | Responsabilidade |
|----------|----------|
| `main` | Produção e releases oficiais |
| `Sis-Int` | Integração geral do sistema |
| `Plat` | Equipe Plataforma |
| `DT` | Equipe Digital Twin |
| `MA` | Equipe Multiagents |
| `VV` | Equipe Verificação e Validação |
| `Plat-Dev` | Desenvolvimento da equipe Plataforma |
| `DT-Dev` | Desenvolvimento da equipe Digital Twin |
| `MA-Dev` | Desenvolvimento da equipe Multiagents |
| `VV-Dev` | Desenvolvimento da equipe V&V |
| `us-xxxx` | Desenvolvimento de uma User Story específica |

---

# Fluxo Geral

```text
User Story
     ↓
Equipe-Dev
     ↓
Equipe
     ↓
Sis-Int
     ↓
main
     ↓
Tag de Versão
```

# 1. Criando a Branch de Integração

A branch `Sis-Int` será responsável por integrar o trabalho de todas as equipes.

```bash
git checkout -b Sis-Int
```

Verificando as branches:

```bash
git branch
```

Resultado esperado:

```text
* Sis-Int
  main
```

Após realizar alterações:

```bash
git add .
git commit -m "feat: add new print Sis-Int"
git push origin Sis-Int
```

---

# 2. Criando as Branches das Equipes

Todas as equipes devem nascer a partir da branch de integração.

## Plataforma

```bash
git checkout Sis-Int
git checkout -b Plat
```

Após alterações:

```bash
git add .
git commit -m "feat: add new print Plat"
git push origin Plat
```

---

## Digital Twin

```bash
git checkout Sis-Int
git checkout -b DT
```

Após alterações:

```bash
git add .
git commit -m "feat: add new print DT"
git push origin DT
```

---

## Multiagents

```bash
git checkout Sis-Int
git checkout -b MA
```

Após alterações:

```bash
git add .
git commit -m "feat: add new print MA"
git push origin MA
```

---

## V&V

```bash
git checkout Sis-Int
git checkout -b VV
```

Após alterações:

```bash
git add .
git commit -m "feat: add new print VV"
git push origin VV
```

---

# Estrutura Atual

```text
main
│
└── Sis-Int
    ├── Plat
    ├── DT
    ├── MA
    └── VV
```

---

# 3. Criando as Branches de Desenvolvimento

Cada equipe possui uma branch exclusiva para desenvolvimento interno.

## Plataforma

```bash
git checkout Plat
git checkout -b Plat-Dev
```

```bash
git add .
git commit -m "feat: add new print Plat Dev"
git push origin Plat-Dev
```

---

## Digital Twin

```bash
git checkout DT
git checkout -b DT-Dev
```

```bash
git add .
git commit -m "feat: add new print DT Dev"
git push origin DT-Dev
```

---

## Multiagents

```bash
git checkout MA
git checkout -b MA-Dev
```

```bash
git add .
git commit -m "feat: add new print MA Dev"
git push origin MA-Dev
```

---

## V&V

```bash
git checkout VV
git checkout -b VV-Dev
```

```bash
git add .
git commit -m "feat: add new print VV Dev"
git push origin VV-Dev
```

---

# Estrutura Após Criação das Branches DEV

```text
main
│
└── Sis-Int
    │
    ├── Plat
    │   └── Plat-Dev
    │
    ├── DT
    │   └── DT-Dev
    │
    ├── MA
    │   └── MA-Dev
    │
    └── VV
        └── VV-Dev
```

---

# 4. Criando uma User Story

Cada funcionalidade deve possuir uma branch própria.

Exemplo para a equipe V&V:

```bash
git checkout VV-Dev
git checkout -b us-0001
```

Desenvolvimento inicial:

```bash
git add .
git commit -m "feat: add new print us"
git push origin us-0001
```

Continuação do desenvolvimento:

```bash
git add .
git commit -m "feat: add us complete"
git push origin us-0001
```

---

# Estrutura da User Story

```text
VV
│
└── VV-Dev
     │
     └── us-0001
```

---

# 5. Finalizando uma User Story

Após concluir a implementação:

```bash
git checkout VV-Dev
git merge us-0001
```

Enviar atualização:

```bash
git push origin VV-Dev
```

Fluxo:

```text
us-0001
    ↓
VV-Dev
```

---

# 6. Finalizando o Desenvolvimento da Equipe

Quando todas as User Stories estiverem concluídas:

```bash
git checkout VV
git merge VV-Dev
git push origin VV
```

Fluxo:

```text
us-0001
    ↓
VV-Dev
    ↓
VV
```

---

# 7. Integração Geral do Sistema

Quando as equipes concluírem suas entregas:

```bash
git checkout Sis-Int
```

Integrar cada equipe:

```bash
git merge Plat
git merge DT
git merge MA
git merge VV
```

Enviar:

```bash
git push origin Sis-Int
```

Fluxo:

```text
Plat ─┐
DT   ─┼──► Sis-Int
MA   ─┤
VV   ─┘
```

---

# 8. Publicação da Versão

Quando a integração estiver validada:

```bash
git checkout main
git merge Sis-Int
```

Enviar:

```bash
git push origin main
```

Fluxo:

```text
Sis-Int
    ↓
 main
```

---

# 9. Criando uma Release

Registrar a versão oficial:

```bash
git tag -a v1.0.0 -m "first version"
```

Enviar a tag:

```bash
git push origin v1.0.0
```

---

# Evolução das Versões

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

Cada versão representa um marco importante do projeto após validação da branch principal.

---

# Exemplo Completo de Fluxo

```text
main
│
└── Sis-Int
    │
    ├── Plat
    │   └── Plat-Dev
    │       ├── us-0001
    │       └── us-0002
    │
    ├── DT
    │   └── DT-Dev
    │       └── us-0003
    │
    ├── MA
    │   └── MA-Dev
    │       └── us-0004
    │
    └── VV
        └── VV-Dev
            └── us-0005
```

Fluxo de integração:

```text
us-0005
    ↓
VV-Dev
    ↓
VV
    ↓
Sis-Int
    ↓
main
    ↓
v1.0.0
```

---

# Boas Práticas

- Nunca desenvolver diretamente na `main`.
- Nunca desenvolver diretamente na `Sis-Int`.
- Cada User Story deve possuir sua própria branch.
- Sempre realizar commits pequenos e frequentes.
- Utilizar mensagens de commit padronizadas.
- Validar funcionalidades antes dos merges.
- Criar tags para todas as versões liberadas.

# Política de Merges e Permissões

Para garantir a qualidade do código, a rastreabilidade das entregas e a estabilidade da integração entre as equipes, os merges entre branches seguirão regras específicas de responsabilidade.

## Níveis de Permissão

### Desenvolvedores

Os desenvolvedores podem:

- Criar branches de User Story (`us-xxxx`).
- Realizar commits em suas User Stories.
- Abrir Pull Requests para a branch `*-Dev` da sua equipe.
- Realizar merge da sua User Story para a branch `*-Dev`, quando autorizado pelo fluxo interno da equipe.
- Realizar merge de branch `*-Dev` da equipe para a principal da equipe.

Fluxo permitido:

```text
us-0001
    ↓
Equipe-Dev
```

Exemplo:

```text
us-0001
    ↓
VV-Dev
```

---

### Focais de Equipe

Os focais são responsáveis por validar as entregas da equipe antes da integração com as demais áreas.

Somente os focais podem:

- Realizar merge de branch principal da equipe para Sis-Int.
- Validar funcionalidades concluídas.
- Garantir que os critérios de aceite da User Story foram atendidos.
- Aprovar integrações internas da equipe.

Fluxo permitido:

```text
Equipe-Dev
     ↓
 Equipe
```

Exemplo:

```text
VV-Dev
    ↓
  VV
```

---

### Integração das Equipes

Após validação da branch principal da equipe, somente os focais podem realizar a integração para a branch de integração geral.

Fluxo permitido:

```text
Equipe
   ↓
Sis-Int
```

Exemplo:

```text
VV
 ↓
Sis-Int
```

Os focais deverão garantir que:

- Não existem conflitos pendentes.
- Os testes da equipe foram executados.
- A funcionalidade está pronta para integração com os demais módulos.

---

### Branch Sis-Int

A branch `Sis-Int` representa a integração completa do sistema.

Nesta etapa:

- Todas as equipes já validaram suas entregas.
- As funcionalidades já passaram pela validação dos focais.
- O sistema encontra-se pronto para validação final.

---

### Publicação na Main

A branch `main` representa o ambiente oficial do projeto.

Por questões de rastreabilidade:

> Kaio realizará merges da branch `Sis-Int` para a branch `main`.

Fluxo permitido:

```text
Sis-Int
    ↓
  main
```

Responsabilidades nesta etapa:

- Validar a integração final.
- Verificar estabilidade do sistema.
- Criar versões oficiais.
- Criar tags de release.
- Autorizar a publicação da versão.

---

## Fluxo Completo de Permissões

```text
Desenvolvedor
     │
     ▼
 User Story
     │
     ▼
 Equipe-Dev
     │
     │ (Merge realizado pelos desenvolvedores da equipe)
     ▼
 Branch da Equipe
     │
     │ (Merge realizado apenas pelos Focais)
     ▼
    Sis-Int
     │
     │ (Merge realizado apenas pelos Focais)
     ▼
     main
     │
     │ (Merge realizado exclusivamente por Kaio)
     ▼
 Release / Tag
```

---

## Resumo das Responsabilidades

| Origem | Destino | Responsável |
|----------|----------|----------|
| `us-xxxx` | `Equipe-Dev` | Desenvolvedor |
| `Equipe-Dev` | `Equipe` | Desenvolvedor |
| `Equipe` | `Sis-Int` | Focal da Equipe |
| `Sis-Int` | `main` | Kaio |
| `main` | Tag (`v1.0.0`, `v2.0.0`) | Kaio |

---

## Governança

Nenhuma funcionalidade deverá chegar à branch `main` sem passar pelas seguintes etapas:

```text
User Story
    ↓
Equipe-Dev
    ↓
Equipe
    ↓
Sis-Int
    ↓
main
    ↓
Release
```

Esse processo garante que todas as equipes tenham visibilidade do projeto, que as integrações ocorram de forma controlada e que a versão publicada tenha sido validada por todos os níveis de desenvolvimento e integração.

Observação: As branches do repositório oficial estão nomeadas em letras minúsculas.
