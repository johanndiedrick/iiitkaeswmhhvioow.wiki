# Convert all m4a to mp3

```for f in *.m4a; do ffmpeg -i "$f" -acodec libmp3lame -ab 256k "${f%.m4a}.mp3"; done```

# Replace spaces with underscores in filenames

```for file in *; do mv "$file" `echo $file | tr ' ' '_'` ; done```