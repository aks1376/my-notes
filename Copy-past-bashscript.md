# Bash script Copy and Paste alias

To copy and paste angular library with bash script we can write simple script and aliases

> Note: this code wrote for windows os git bash

## Copy files path to clipboard

To copy directories and files in clipboard add this alias in `.bashrc` file 

```
alias cpall="ls -d $(pwd)/dist/<project-name>/* | tr '\n' ' ' | clip"
alias ca="cpall"
```

## Paste files

To paste files add this function and alias in `.bashrc` file

```
alias pasteall='{
    x=$(powershell -Command "Get-Clipboard");
    for path in $x; do
        pasteLibFunc $path;
    done
}'
alias pa="pasteall"

pasteLibFunc() {
    copiedPath=$1;
    if [ -d "$copiedPath" ]; then
        libName=$(basename $copiedPath);
        libDestPath="$(pwd)/node_modules/@<project-name>/${libName}";
        rm -rf $libDestPath;
        cp -r $copiedPath $libDestPath;
        echo -e "Copied \e[32m${libName}\e[0m successfully";
    else
        echo -e "Path \e[32m'$copiedPath'\e[0m  does not exist";
    fi
}
```
