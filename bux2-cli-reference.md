# bux2 cli reference
A reference for bux2 cli subcommands and options.

## Cli overview
```
$ bux2 --help
bux2: A refreshingly simple *B*uild2 *UX*.

Usage: bux2 <COMMAND>

Commands:
  generate  Only generate build2 files. Done automatically when running most other commands
  init      Initialize a profile specified in `bux2.toml`
  deinit    Deinitialize and remove an active profile
  fetch     Fetch dependencies
  clean     Remove build artifacts
  build     Build a profile
  publish   Publish the package to https://cppget.org
  ci        Submit the package to build2 ci
  new       Generate a new template package
  help      Print this message or the help of the given subcommand(s)

Options:
  -h, --help
          Print help (see a summary with '-h')

  -V, --version
          Print version
```

## build
```
$ bux2 build --help
Build a profile.

Usage: bux2 build --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -h, --help
          Print help (see a summary with '-h')
```

## init
```
$ bux2 init --help
Initialize a profile specified in `bux2.toml`.

Usage: bux2 init --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -h, --help
          Print help (see a summary with '-h')
```
## deinit
```
$ bux2 deinit --help
Deinitialize and remove an active profile.

Usage: bux2 deinit --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -h, --help
          Print help (see a summary with '-h')
```
## new
```
$ bux2 new --help
Generate a new template package.

Usage: bux2 new <NAME>

Arguments:
  <NAME>


Options:
  -h, --help
          Print help (see a summary with '-h')
```
# ci
```
$ bux2 ci --help
Submit the package to build2 ci.

Usage: bux2 ci --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -h, --help
          Print help (see a summary with '-h')
```
## fetch
```
$ bux2 fetch --help
Fetch dependencies.

Usage: bux2 fetch --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -h, --help
          Print help (see a summary with '-h')
```
## clean
```
$ bux2 clean --help
Remove build artifacts.

Usage: bux2 clean [OPTIONS] --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -r, --recursive


  -h, --help
          Print help (see a summary with '-h')
```

# publish
```
$ bux2 publish --help
Publish the package to https://cppget.org.

Usage: bux2 publish --profile <PROFILE>

Options:
  -p, --profile <PROFILE>


  -h, --help
          Print help (see a summary with '-h')
```
