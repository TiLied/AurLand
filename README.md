# AurLand
Simple helper for aur to automate downloading, installing, and updating aur packages. To download visit [releases](https://github.com/TiLied/AurLand/releases).

## Notes
> It is NOT a pacman wrapper, you can NOT update core/extra packages with it.
>
> It does NOT resolve any aur dependencies, each aur package needs to be installed explicitly.
>
> PKGBUILD is printed when installing a package, also, when updating, a diff is printed. There won't be an option to make it less verbose, especially with the recent aur accident...
>
> Why is it not available on aur? Registration is closed, maybe later, for now to download visit [releases](https://github.com/TiLied/AurLand/releases).

## Requires:
- [pacman](https://archlinux.org/packages/?q=pacman) (-Qqm, -Rs)
- [makepkg](https://archlinux.org/packages/?q=base-devel) (-si)
- [git](https://archlinux.org/packages/?q=git) (clone, pull, diff, rev-parse)

## aurland --help:
```bash
Description:
  AurLand is an aur helper.

Usage:
  aurland [command] [options]

Options:
  -dp, --data-prefix <path>           Path for an AurLand data prefix. By default (empty string), AurLand uses XDG_DATA_HOME.
  -s, --sync                          Sync already installed aur packages with AurLand. 
                                      Same as the sync command. 
                                      Runs first if multiple options are specified.
                                      ---
  -u, --update                        Update already installed aur packages with AurLand. 
                                      Same as the update command.
                                      Runs second if multiple options are specified.
                                      ---
  -i, --install <package> (REQUIRED)  Install aur package with AurLand. 
                                      Same as the install command.
                                      Runs third if multiple options are specified.
                                      ---
  -r, --remove <package> (REQUIRED)   Remove aur package with AurLand.
                                      Same as the remove command.
                                      Runs fourth if multiple options are specified.
                                      Note: Needs to a sudo.
                                      ---
  -?, -h, --help                      Show help and usage information
  --version                           Show version information

Commands:
  sync               Sync already installed aur packages with AurLand.
  update             Update aur packages.
  install <package>  Install aur package.
  remove <package>   Remove aur package. Note: Needs to a sudo.
  clear              Clear AurLand git folder.
```

## Examples

Run to synchronize foreign packages with AurLand:
```bash
aurland sync
```
> [!IMPORTANT]
> Always run sync before any other commands.

To update any existing aur packages, run:
```bash
aurland update
```
To install an aur package, run:
```bash
aurland install pkgname
```
To remove an aur package, run:
```bash
aurland remove pkgname
```
> [!Note]
> Sudo is required.

To clear the git folder, run:
```bash
aurland clear
```
Or to clear the whole AurLand folder, run:
```bash
aurland clear --all
```
To specify the data prefix, where package info is stored, run any command with the option `--data-prefix`:
```bash
aurland sync --data-prefix "./"
aurland update --data-prefix "./"
aurland install pkgname --data-prefix "./" 
```
You may wonder why there are options that do the same thing as commands, with options, you can run aurland once. For example, the above can be simplified as:
```bash
aurland --data-prefix "./" --sync --update --install pkgname
```
