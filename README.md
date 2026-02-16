# Monorepo Bootstrap

Um template bootstrap completo para projetos monorepo usando Turborepo, Biome, Node.js 24.13.1 e pnpm 10.29.3, com configurações otimizadas para VSCode, EditorConfig e NVM.

## 🚀 Características

- ⚡ **Turborepo** - Build system de alta performance para monorepos
- 🎨 **Biome** - Linter e formatter rápido e moderno (substituindo Prettier)
- 📦 **pnpm** - Gerenciador de pacotes eficiente com workspace support
- 🔧 **Node.js 24.13.1** - Versão específica gerenciada via `.nvmrc`
- 💻 **VSCode** - Configurações pré-definidas para formatação automática
- 📝 **EditorConfig** - Padronização de estilo de código entre editores
- 🏗️ **TypeScript** - Suporte completo para TypeScript

## 📋 Pré-requisitos

- **Node.js** >= 24 (recomendado: 24.13.1 via NVM)
- **pnpm** 10.29.3
- **NVM** (opcional, mas recomendado para gerenciar versão do Node)

## 🛠️ Instalação

### 1. Clonar o repositório

```bash
git clone <seu-repositorio>
cd monorepo-bootstrap
```

### 2. Instalar Node.js via NVM (recomendado)

```bash
nvm install
nvm use
```

Ou instale manualmente o Node.js 24.13.1.

### 3. Instalar dependências

```bash
pnpm install
```

## 📁 Estrutura do Projeto

```
monorepo-bootstrap/
├── apps/              # Aplicações do monorepo
│   └── .gitkeep
├── packages/          # Pacotes compartilhados
│   └── .gitkeep
├── .editorconfig     # Configurações de estilo do editor
├── .gitignore        # Arquivos ignorados pelo Git
├── .nvmrc            # Versão do Node.js para NVM
├── .vscode/          # Configurações do VSCode
│   ├── extensions.json
│   ├── launch.json
│   └── settings.json
├── biome.json        # Configurações do Biome
├── package.json      # Configurações do workspace root
├── pnpm-workspace.yaml # Configuração do workspace pnpm
├── turbo.json        # Configurações do Turborepo
└── README.md         # Este arquivo
```

## 🎯 Scripts Disponíveis

Execute os scripts a partir da raiz do projeto:

```bash
# Desenvolvimento - executa dev em todos os workspaces
pnpm dev

# Build - compila todos os workspaces
pnpm build

# Lint - executa lint em todos os workspaces
pnpm lint

# Verificação de tipos TypeScript
pnpm check-types
```

## ⚙️ Configurações Incluídas

### Biome

- **Formatter**: Habilitado com indentação por espaços
- **Linter**: Regras recomendadas habilitadas
- **Organização de imports**: Automática
- **Quote style**: Double quotes

### VSCode

- **Formatação automática**: Habilitada ao salvar
- **Default formatter**: Biome para JS/TS/JSX/TSX
- **Code actions**: Organização de imports e correções automáticas
- **Exclusões**: `node_modules`, `.turbo`, `dist`, `build` ocultos do explorer

### EditorConfig

- **Indentação**: Espaços (2 caracteres)
- **Fim de linha**: LF
- **Charset**: UTF-8
- **Trim trailing whitespace**: Habilitado
- **Insert final newline**: Habilitado

### Turborepo

- **UI**: Terminal UI (TUI)
- **Cache**: Habilitado para builds
- **Dependências**: Configuradas para build, lint e check-types

## 🏃 Como Usar

### Criar uma nova aplicação

```bash
cd apps
# Crie seu projeto aqui
```

### Criar um novo pacote compartilhado

```bash
cd packages
# Crie seu pacote aqui
```

### Adicionar dependências

```bash
# Adicionar dependência em um workspace específico
pnpm add <package> --filter <workspace-name>

# Adicionar dependência no root
pnpm add -D <package> --workspace-root
```

## 📦 Gerenciamento de Versões

- **Node.js**: 24.13.1 (definido em `.nvmrc`)
- **pnpm**: 10.29.3 (definido em `packageManager`)
- **Engines**: Node >= 24 (definido em `engines`)

## 🔧 Tecnologias

- [Turborepo](https://turborepo.org/) - Build system
- [Biome](https://biomejs.dev/) - Linter e formatter
- [pnpm](https://pnpm.io/) - Gerenciador de pacotes
- [TypeScript](https://www.typescriptlang.org/) - Linguagem de programação

## 📝 Notas

- Este projeto usa **Biome** ao invés de Prettier para formatação
- A configuração do VSCode está otimizada para formatação automática com Biome
- Use `nvm use` sempre que entrar no projeto para garantir a versão correta do Node.js
- Os diretórios `apps/` e `packages/` estão vazios inicialmente - adicione seus projetos conforme necessário

## 📄 Licença

[Adicione sua licença aqui]

---

**Criado com ❤️ para projetos monorepo modernos**
