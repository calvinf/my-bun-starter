# My Bun Starter

Core components:

- [mise](https://mise.jdx.dev/) for [Node.js](https://nodejs.org/) and [Bun](https://bun.sh/)
  - Bun is the package manager
  - [tests](https://bun.sh/guides/test) with `bun:test`
- [hk](https://hk.jdx.dev/) for git hooks (`bun fmt`, `bun lint`, `bun check`, and tests)
- [`bun fmt`](https://bun.com/docs/format), [`bun lint`](https://bun.com/docs/lint), and [`bun check`](https://bun.com/docs/runtime/check)
- [Vite](https://vite.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [React 19](https://react.dev/)
- [Tailwind 4](https://tailwindcss.com/)

This template provides a minimal setup to get React working in Vite with HMR.

This starter uses [SWC](https://swc.rs/) via [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) for Fast Refresh.

Formatting and linting keep the existing `.oxfmtrc.json` and `.oxlintrc.json` configs. `bun lint` does not yet run `react/react-compiler`, so the lint scripts pass `--allow-unsupported`.

## Setup

```sh
mise install
bun install
```

# VS Code

We recommend the [Oxc](https://marketplace.visualstudio.com/items?itemName=oxc.oxc-vscode) extension for linting and formatting, and the [mise](https://marketplace.visualstudio.com/items?itemName=hverlin.mise-vscode) extension for runtimes. CLI and git hooks use `bun fmt`, `bun lint`, and `bun check`.
