# blood-apidiff

Tells you whether a new version of a [Blood](https://github.com/anomalyco/blood) package breaks the code that uses it.

```console
$ blood-apidiff v0.1.0
BREAKING  batatui.RatatuiLogo: struct removed
BREAKING  batatui.RatatuiLogo.render: fn removed
ok        batatui.BatatuiLogo: struct added
ok        batatui.App: field `launch_separately` added

2 breaking, 2 compatible
```

(Shortened from a real run on [batatui](https://github.com/orhun/batatui).)

This is a community project. It is not part of Blood and the Blood team does not endorse it. Blood is pre-alpha, so expect this tool to need updates as the language changes.

## Install

You need `blood` 0.0.22, `git` and `tar` on your `PATH`.

```sh
git clone https://github.com/yuseferi/blood-apidiff
cd blood-apidiff
blood build -o blood-apidiff
```

## Use

Run it in a package folder:

```sh
blood-apidiff v0.1.0                  # that tag against the files you have now
blood-apidiff v0.1.0 v0.2.0           # two revisions
blood-apidiff ../old ../new           # two folders
blood-apidiff --package pkg/csv main  # a package inside a workspace
blood-apidiff --json v0.1.0           # for scripts
```

| Exit code | Meaning |
|---|---|
| 0 | Nothing breaking |
| 1 | At least one breaking change |
| 2 | The comparison could not be made |

It reads both versions with the `blood` on your `PATH`, whatever toolchain each one pins. Set `BLOOD_TOOLCHAIN` to choose another.

## What counts as breaking

A change is breaking when code that compiled against the old version can stop compiling. Some of Blood's rules are easy to miss:

- **Removing a failure** from `fails` breaks callers. `?` on a call that can't fail is an error, and so is a `catch` arm nothing reaches.
- **Adding a private field** to a struct that had none stops other packages building it, even with a default.
- **Adding a field with a default** is fine for a struct, but giving a one-field enum variant a second field breaks `.A(x)`.
- **Adding an enum variant** breaks a `match` without `_`.
- **Renaming a parameter** is fine, because Blood calls are positional.

`rules_tests.blood` checks the rules against the compiler. Each case compiles a small user package against a library before and after a change, and the test fails if the compiler and the tool disagree.

## Limits

- It compares declarations, not behaviour. A function that returns something different with the same signature is not reported.
- Constant values, default values and `requires`/`ensures` clauses are not compared.
- Any change to the declaration of a layer, bundle, constant or refined type is reported as breaking, even if it is harmless.
- Spelling matters: writing `std.Vec<u64>` where you had `Vec<u64>` is reported as a change.
- Both versions must load with the compiler you use. In a workspace, that means every package in it.
- Large workspaces are slow, because `blood map` reads all of them.

## Contributing

Pull requests are welcome, from anyone. For a wrong or missing rule, add a case to `cases()` in `rules_tests.blood` that shows it, then run `blood test`. The rules test runs the compiler over a hundred times and takes a few minutes.

## AI use

Much of this code was written with an AI agent. The rules are checked against the Blood compiler, as described above.

## License

[MIT](LICENSE)
