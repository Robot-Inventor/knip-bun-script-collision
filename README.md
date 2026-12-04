# Knip: Bun built-in commands are shadowed by package.json scripts

Reproduced with Bun 1.4.5 and Knip 6.51.1:

```sh
bun install
bun run lint
```

## Expected Behavior

Knip treats `bun build ./scripts/cron.ts` as a Bun built-in command and completes its analysis.

## Actual Behavior

Knip crashes with `ENOTDIR` while checking `scripts/cron.ts/.gitignore`.

```console
$ bun run lint
Analyzing workspace…
293 |             return !group.negated;
294 |     }
295 | };
296 | const read = (filePath, isPresent, unreadable) => {
297 |     const noFollow = filePath.endsWith('/.gitignore');
298 |     const probe = noFollow ? lstatSync : statSync;
                                               ^
ENOTDIR: not a directory, lstat '/home/username/repos/knip-bun-script-collision/scripts/cron.ts/.gitignore'
    path: "/home/username/repos/knip-bun-script-collision/scripts/cron.ts/.gitignore",
 syscall: "lstat",
   errno: -20,
    code: "ENOTDIR"

      at read (/home/username/repos/knip-bun-script-collision/node_modules/globster/dist/gitignore.js:298:42)
      at dir (/home/username/repos/knip-bun-script-collision/node_modules/globster/dist/gitignore.js:426:45)
      at isIgnored (/home/username/repos/knip-bun-script-collision/node_modules/globster/dist/gitignore.js:436:22)
      at handleFile (/home/username/repos/knip-bun-script-collision/node_modules/knip/dist/util/create-input-handler.js:77:38)
      at storeConfigFilePath (/home/username/repos/knip-bun-script-collision/node_modules/knip/dist/WorkspaceWorker.js:279:41)
      at runPlugins (/home/username/repos/knip-bun-script-collision/node_modules/knip/dist/WorkspaceWorker.js:303:17)
      at build (/home/username/repos/knip-bun-script-collision/node_modules/knip/dist/graph/build.js:222:48)
      at async <anonymous> (/home/username/repos/knip-bun-script-collision/node_modules/knip/dist/run.js:70:136)
      at async <anonymous> (/home/username/repos/knip-bun-script-collision/node_modules/knip/dist/run-cli.js:24:35)

Bun v1.4.5 (Linux x64)
error: script "lint" exited with code 1
```
