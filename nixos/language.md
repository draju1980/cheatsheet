# The Nix language

[Back to Nix and NixOS](README.md)

Small and lazy: nothing is computed until it is needed. There are no loops, and a value never changes.

Try it: `nix repl`, then `:l <nixpkgs>` or `:lf .` for your flake. `:p` prints everything, `:t` shows the type, `:q` leaves.

## Values

```nix
{
  text = "hello";
  number = 42;
  yes = true;
  nothing = null;
  file = ./config.toml;              # a path. Relative to this file, no quotes
  list = [ "a" "b" 3 ];              # spaces, no commas
  set = { name = "web"; port = 80; };
  nested.value.works = 1;            # same as nested = { value = { works = 1; }; }
  long = ''
    Many lines. The spaces in front are cut off.
    A shell variable needs two quotes: ''${HOME}
  '';
}
```

**`./file` copies the file into the store, where everybody can read it.** Never do this with a secret.

## Names and functions

```nix
let
  port = 8080;
  greet = name: "hello ${name}";              # one argument
  add = a: b: a + b;                          # two
  server = { host, port ? 80, ... }: "${host}:${toString port}";    # a set, with a default
  base = { a = 1; b = 2; };
in
{
  inherit port;                               # same as port = port
  one = greet "Raju";
  two = add 1 2;                              # no brackets, no commas
  three = server { host = "web"; };
  merged = base // { b = 3; };                # right side wins. NOT deep
  has = base ? a;                             # is it there?
  safe = base.x or "default";
  size = if port > 1024 then "high" else "low";
}
```

## Often used

```nix
{ lib }:
{
  doubled = map (x: x * 2) [ 1 2 3 ];
  big = builtins.filter (x: x > 1) [ 1 2 3 ];
  hosts = lib.mapAttrs (name: ip: "${name}=${ip}") { web = "10.0.0.1"; db = "10.0.0.2"; };
  made = lib.genAttrs [ "web" "db" ] (name: { hostName = name; });
  text = lib.concatStringsSep "," [ "a" "b" ];
  some = lib.optionals true [ "only if true" ];
  deep = lib.recursiveUpdate { a.b = 1; } { a.c = 2; };    # deep merge
  data = builtins.fromJSON ''{"port": 80}'';
  json = builtins.toJSON { port = 80; };
}
```

| Written | Means |
|---|---|
| `with pkgs; [ jq curl ]` | Look for these names in `pkgs`. Only for short lists |
| `import ./x.nix { }` | Read a file and call the function in it |
| `rec { a = 1; b = a; }` | The set may use itself. Better use `let` |
| `"${pkgs.jq}/bin/jq"` | Full path to a program. Nix then knows that you need it |
| `lib.getExe pkgs.jq` | The same, shorter |

## A script with all it needs

```nix
{ pkgs }:
pkgs.writeShellApplication {
  name = "check-cert";
  runtimeInputs = [ pkgs.openssl pkgs.coreutils ];
  text = ''
    echo | openssl s_client -connect "$1:443" -servername "$1" 2>/dev/null | openssl x509 -noout -enddate
  '';
}
```

`writeShellApplication` runs ShellCheck and sets `errexit`, `nounset` and `pipefail`. A mistake in the script stops the build.

## A package

```nix
{ lib, buildGoModule, fetchFromGitHub }:
buildGoModule rec {
  pname = "shop";
  version = "1.4.2";
  src = fetchFromGitHub {
    owner = "acme";
    repo = "shop";
    rev = "v${version}";
    hash = lib.fakeHash;          # build once, then put in the hash from the error message
  };
  vendorHash = lib.fakeHash;
  meta = {
    description = "Shop API";
    license = lib.licenses.mit;
    mainProgram = "shop";
  };
}
```

| Language | Builder |
|---|---|
| Go | `buildGoModule` |
| Rust | `rustPlatform.buildRustPackage` |
| Python | `python3Packages.buildPythonApplication` |
| Node | `buildNpmPackage` |
| Java | `maven.buildMavenPackage`, or `gradle` with its setup hook |
| C, C++, other | `stdenv.mkDerivation` |

A build has **no internet**. Only a fetch with a known hash may use the network. That is why each download needs a hash.

## Change a package

```nix
final: prev: {
  # This is an overlay. It applies everywhere the package is used
  nginx = prev.nginx.overrideAttrs (old: {
    patches = (old.patches or [ ]) ++ [ ./fix-cve.patch ];
  });
}
```

`override` changes the **arguments** of a package (switch a feature on). `overrideAttrs` changes the **build** (patch, version).

## Check and format

| Command | Use |
|---|---|
| `nixfmt FILE.nix` | Format. This is the official style |
| `nix fmt` | The formatter of your flake |
| `statix check .` | Bad habits |
| `deadnix .` | Code that nobody uses |
| `nix-instantiate --parse FILE.nix` | Only the syntax |
| `nix eval .#nixosConfigurations.web-1.config.networking.hostName` | One value |
