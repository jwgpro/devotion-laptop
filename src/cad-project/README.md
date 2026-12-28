# CAD project

FreeCAD project source file for mechanical parts.

> [!IMPORTANT]
> Actual files pending release.

Built with versions:

- FreeCAD 1.1.1
- Sheetmetal workbench 8.11

Reference models are under [ref](ref/) to be imported into the FreeCAD project. They're split out to keep the project file size low, as it gets duplicated with every git commit.

## Plaintext git diffs

Most people won't need this or care about it, but you can use `fcinfo` to get a readable `git diff` from a changed FCStd file. This is explained [here](https://wiki.freecad.org/WebTools_Git), and summarised below, assuming a GNU/Linux or POSIX environment.

- Download https://github.com/FreeCAD/FreeCAD/blob/master/src/Tools/fcinfo
- Move it to somewhere in your `PATH`
- Make it executable, e.g. `chmod a+x fcinfo`
- Ensure the shebang at the top of the `fcinfo` script points to a valid python3, i.e. the output of `which python3`
- Add the following to `~/.gitconfig`:
  ```
  [diff "fcinfo"]
  textconv = sh -c '$(which fcinfo) --gui "$0"'
  ```
- (The [.gitattributes](.gitattributes) file already declares `fcinfo` to be used for FCStd diffs in this project)

## Licence

CERN-OHL-S-2.0
