# Analyze

| command | example | comment
| ------- | ------- | -------
| print all metadata | `ffprobe -v error -show_format -show_streams <FILE>`
| print bitrate data without element (`bit_rate=`) from audio stream | `ffprobe -v error -show_entries stream=bit_rate -select_streams a -of default=noprint_wrappers=1:nokey=1 <FILE>` | Can return "N/A" for example `weba`; try `format=bit_rate` instead of `stream=bit_rate`.
| print bitrate data without element (`bit_rate=`) from audio stream, using `format=bit_rate` | `ffprobe -v error -show_entries format=bit_rate -select_streams a -of default=noprint_wrappers=1:nokey=1 <FILE>`
| print bitrate data without element (`bit_rate=`) from audio stream, all files in directory | `for i in *.<FILE EXT>; do echo "$i"; ffprobe -v error -show_entries stream=bit_rate -select_streams a -of default=noprint_wrappers=1:nokey=1 "$i"; done;`
| print bitrate data without element (`bit_rate=`) from audio stream, all files in directory if bitrate above 128Kb |  `for i in *.<FILE EXT>; do br=$(ffprobe -v error -show_entries stream=bit_rate -select_streams a -of default=noprint_wrappers=1:nokey=1 "$i"); if [ "$br" -gt 128000 ]; then echo "$br $i"; fi; done;`

# Crop
| command | example
| ------- | -------
| crop sound, copy stream | `ffmpeg -ss <SECONDS> -to <SECONDS> -i "<INPUT FILE>" -acodec copy <OUTPUT FILE>`
| crop sound, re-encode stream | `ffmpeg -ss <SECONDS> -to <SECONDS> -i "<INPUT FILE>" -acodec <ENCODING> <OUTPUT FILE>`

# Encode to MP3
* [FFmpeg MP3 Encoding Guide](https://trac.ffmpeg.org/wiki/Encode/MP3)
* Print expected file output `for i in *.<FILE EXT>; do echo "$(basename "${i/.<FILE EXT>}").mp3"; done;`

| command | example
| ------- | -------
| `VBR` | `ffmpeg -i <INPUT FILE>.* -vn -codec:a libmp3lame -q:a 0 <OUTPUT FILE>.mp3`
| `VBR`, all files in a directory | `for i in *.<FILE EXT>; do ffmpeg -i "$i" -vn -codec:a libmp3lame -q:a 0 "$(basename "${i/.<FILE EXT>}").mp3"; done;`
| `CBR`, `128kb` | `ffmpeg -i <INPUT FILE>.* -vn -codec:a libmp3lame -b:a 128k <OUTPUT FILE>.mp3`
| `CBR`, `128kb`, all files in a directory | `for i in *.<FILE EXT>; do ffmpeg -i "$i" -vn -codec:a libmp3lame -b:a 128k "$(basename "${i/.<FILE EXT>}").mp3"; done;`
| `CBR`, preserve bitrate, all files in a directory | `for i in *.<FILE EXT>; do br=$(ffprobe -v error -show_entries stream=bit_rate -select_streams a -of default=noprint_wrappers=1:nokey=1 "$i"); ffmpeg -i "$i" -vn -codec:a libmp3lame -b:a $br "$(basename "${i/.<FILE EXT>}").mp3"; done;`
