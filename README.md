# turbo finds 0 packages when `pnpm-workspace.yaml` has an empty `catalog:` key

Reported upstream as [vercel/turborepo#15569](https://github.com/vercel/turborepo/issues/15569).

This is a minimal reproduction for a Turborepo bug. It is the `with-shell-commands` example from `npx create-turbo@canary -e with-shell-commands`, with one change: the last line of `pnpm-workspace.yaml` is `catalog:` with no value.

```yaml
packages:
  - apps/*
  - packages/*
catalog:
```

The second commit holds that change and nothing else.

## Steps

1. Run `pnpm install`. It succeeds.
2. Run `pnpm exec turbo ls`. turbo 2.11.17-canary.2 prints `0 no packages (pnpm9)`.
3. Run `pnpm exec turbo ls -vv`. The debug log shows the cause:
   `unable to read pnpm-workspace.yaml: YAML parsing error: catalog must be a map of package versions`
4. Change the last line to `catalog: {}` and run `pnpm exec turbo ls` again. It lists all 5 packages.

To see the last good version, set `turbo` to `2.11.14` in `package.json`, run `pnpm install`, and run `pnpm exec turbo ls`. It lists all 5 packages with the bare `catalog:` key.

| turbo | bare `catalog:` | `catalog: {}` |
| --- | --- | --- |
| 2.11.14 | 5 packages | 5 packages |
| 2.11.15-canary.2 and later, up to 2.11.17-canary.2 | **0 packages** | 5 packages |

---

# Turborepo starter with shell commands

This Turborepo starter is maintained by the Turborepo core team. This template is great for issue reproductions and exploring building task graphs without frameworks.

## Using this example

Run the following command:

```sh
npx create-turbo@latest -e with-shell-commands
```

### For bug reproductions

Giving the Turborepo core team a minimal reproduction is the best way to create a tight feedback loop for a bug you'd like to report.

Because most monorepos will rely on more tooling than Turborepo (frameworks, linters, formatters, etc.), it's often useful for us to have a reproduction that strips away all of this other tooling so we can focus _only_ on Turborepo's role in your repo. This example does exactly that, giving you a good starting point for creating a reproduction.

- Feel free to rename/delete packages for your reproduction so that you can be confident it most closely matches your use case.
- If you need to use a different package manager to produce your bug, run `pnpm dlx @turbo/workspaces convert` to switch package managers.
- It's possible that your bug really **does** have to do with the interaction of Turborepo and other tooling within your repository. If you find that your bug does not reproduce in this minimal example and you're confident Turborepo is still at fault, feel free to bring that other tooling into your reproduction.

## What's inside?

This Turborepo includes the following packages:

### Apps and Packages

- `app-a`: A final package that depends on all other packages in the graph and has no dependents. This could resemble an application in your monorepo that consumes everything in your monorepo through its topological tree.
- `app-b`: Another final package with many dependencies. No dependents, lots of dependencies.
- `pkg-a`: A package that defines all of the example's task scripts.
- `pkg-b`: A package with _almost_ all of the example's task scripts.
- `tooling-config`: A package to simulate a common configuration used for all of your repository. This could resemble a configuration for tools like TypeScript or ESLint that are installed into all of your packages.

### Some commands to try

Run tasks with the repository's pinned version of `turbo`:

- `pnpm turbo build lint check-types`: Runs all tasks in the default graph.
- `pnpm turbo build`: A basic command to build `app-a` and `app-b` in parallel.
- `pnpm turbo build --filter=app-a`: Builds only `app-a` and its dependencies.
- `pnpm turbo lint`: Runs lints in all packages in parallel.
