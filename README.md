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

MIT License

---

## 🔨 Como Este Projeto Foi Criado

Esta seção documenta o processo passo a passo usado para criar este bootstrap. Use estas instruções para reproduzir o projeto ou criar uma nova versão quando novas versões das ferramentas surgirem.

### Passo 1: Criar projeto base com Turborepo

```bash
cd  ~/projetos
pnpm dlx create-turbo@latest
```

Isso cria a estrutura inicial do Turborepo.

### Passo 2: Configurar versão do Node.js

```bash
echo "24.13.1" > .nvmrc
```

Isso define a versão específica do Node.js para o projeto.

### Passo 3: Criar arquivo .editorconfig

Crie o arquivo `.editorconfig` com as seguintes configurações:

```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

### Passo 4: Atualizar package.json

Atualize o `package.json` com:

- `"packageManager": "pnpm@10.29.3"`
- Adicionar `engines`:
  ```json
  "engines": {
    "node": ">=24"
  }
  ```
- Remover `"prettier": "^3.7.4"` de `devDependencies` (se existir)
- Remover scripts relacionados ao Prettier (se existirem)

### Passo 5: Limpar dependências e reestruturar

```bash
rm -rf node_modules
```

### Passo 6: Atualizar configurações do VSCode

Atualize `.vscode/settings.json` com configurações para Biome (formatação automática, default formatter, code actions).

### Passo 7: Reestruturar diretórios

```bash
rm -rf apps
rm -rf packages

mkdir apps
mkdir packages

touch apps/.gitkeep
touch packages/.gitkeep
```

Isso remove os apps/packages padrão e cria diretórios vazios com `.gitkeep` para mantê-los no Git.

### Passo 8: Renomear README

```bash
mv README.md TURBOREPO.md
touch README.md
```

Isso preserva o README original do Turborepo e cria um novo README.md para documentação do bootstrap.

### Passo 9: Configurar arquivos do VSCode

Certifique-se de ter os seguintes arquivos em `.vscode/`:
- `settings.json` - Configurações do editor
- `extensions.json` - Extensões recomendadas
- `launch.json` - Configurações de debug

### Passo 10: Instalar e configurar Biome

```bash
pnpm add -D -E @biomejs/biome --workspace-root
pnpm exec biome init
```

### Passo 11: Configurar Biome

Adicione ao `biome.json`:

```json
"formatter": {
  "indentStyle": "space"
}
```

### Passo 12: Instalar dependências

```bash
pnpm install
```

### Resumo dos Comandos Completos

```bash
# 1. Criar projeto base
cd ~/projetos
pnpm dlx create-turbo@latest

# 2. Configurar Node.js
echo "24.13.1" > .nvmrc

# 3. Criar .editorconfig (criar arquivo manualmente)

# 4. Atualizar package.json (editar manualmente)

# 5. Limpar
rm -rf node_modules

# 6. Adicionar arquivos .vscode manualmente

# 7. Reestruturar diretórios
rm -rf apps packages
mkdir apps packages
touch apps/.gitkeep packages/.gitkeep

# 8. Renomear README
mv README.md TURBOREPO.md
touch README.md

# 9. Instalar Biome
pnpm add -D -E @biomejs/biome --workspace-root
pnpm exec biome init

# 10. Configurar biome.json (editar manualmente)
Adicione "indentStyle": "space" em "formatter"

# 12. Instalar dependências
pnpm install
```

### Notas para Versões Futuras

Ao atualizar este bootstrap para novas versões:

1. Verifique as versões mais recentes de:
   - Turborepo (`pnpm dlx create-turbo@latest` sempre usa a versão mais recente)
   - Node.js (atualize `.nvmrc` e `engines.node`)
   - pnpm (atualize `packageManager`)
   - Biome (atualize a versão em `devDependencies`)

2. Teste todas as configurações após atualizar versões

3. Atualize este README com as novas versões e mudanças

---

**Criado com ❤️ para projetos monorepo modernos**
