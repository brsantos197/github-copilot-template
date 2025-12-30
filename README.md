# GitHub Copilot Template

Template de repositório para projetos TypeScript com convenções recomendadas

## Descrição

Repositório-esqueleto com boas práticas e convenções para projetos TypeScript/Next.js, incluindo:

- ES Modules (`type: "module"` no `package.json`)
- Padrões de importação com extensão (`.ts`, `.js`, `.json`)
- Regras de tipagem (evitar `any`) e padrões para funções/props
- Testes com Vitest (imports explícitos)

Use este template como ponto de partida para novos projetos ou para padronizar um mono-repo.

## Estrutura Sugerida

```
project-root/
├── .github/
│   └── copilot-instructions.md
├── src/
│   ├── app/
│   ├── components/
│   └── lib/
├── package.json
├── tsconfig.json
└── README.md
```

## Convenções Principais

- **Módulos**: ES Modules — `package.json` deve conter `"type": "module"`.
- **Importações**: sempre incluir extensão nos imports (ex.: `import x from './file.js'`).
- **TypeScript**: evitar `any`; usar `interface`/`type` claros.
- **Funções**: receber um único objeto como argumento e retornar um objeto.
- **Documentação**: documentar funções públicas com JSDoc.
- **Testes**: usar Vitest com imports explícitos (`import { describe, it, expect } from 'vitest'`).

Parte destas convenções estão descritas em [.github/copilot-instructions.md](.github/copilot-instructions.md).

## Scripts (exemplo)

Execute os comandos abaixo conforme seu gerenciador de pacotes.

```bash
# Instalar dependências
npm install

# Rodar em modo de desenvolvimento
npm run dev

# Rodar testes
npm test

# Lint (se houver configuração)
npm run lint
```

## Como usar este template

1. Clone o repositório.
2. Atualize `package.json` e `tsconfig.json` conforme necessário.
3. Adapte a estrutura `src/` para seu projeto.
4. Siga as convenções descritas em `.github/copilot-instructions.md`.

## Contribuição

Contribuições são bem-vindas. Sugestões:

- Abra uma issue para discutir mudanças maiores.
- Envie PRs pequenas e focadas.
