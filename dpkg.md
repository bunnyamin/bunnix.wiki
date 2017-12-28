# Unpack debian package files
## dpkg
`$ dpkg -x <file> /extract/to/directory`
`$ for file_STR in ./*; do echo "Processing file: $file_STR..."; dpkg -x $file_STR ./unpacked;done`
## ar
For Linux operative systems with no support for `dpkg`.
* `ar -xv <deb file>`
* `x` extract
* `v` verbose
* cannot set output directory
* `for file_STR in ./*; do if [ "$file_STR" != "__unpacked__" ]; then mkdir -p ./unpacked/$file_STR && cd ./unpacked/$file_STR && echo "Processing file: ../../$file_STR" && ar -xv ../../$file_STR && cd ../..; fi done`
