# Cut clips together with ffmpeg

For a rough cut or a moving moodboard, when you can run commands.

1. Call `get_clips` and wait until every clip you need has a `url`.
2. Download them at once, the links work for 1 hour. Number the files in the order of the cut:

   ```bash
   mkdir -p clips && curl -fL -o clips/01.mp4 "<url>"
   ```

3. Clips differ in size, aspect ratio and frame rate, and some have no sound (`has_audio: false`), so joining them as they are breaks. Bring them to one format first, then join:

   ```bash
   mkdir -p ready && : > list.txt
   for f in clips/*.mp4; do
     out="ready/$(basename "$f")"
     if ffprobe -v error -select_streams a -show_entries stream=index -of csv=p=0 "$f" | grep -q .; then
       sound=(-map 0:a:0)
     else
       sound=(-map 1:a:0)
     fi
     ffmpeg -v error -nostdin -y -i "$f" -f lavfi -i anullsrc=r=48000:cl=stereo -map 0:v:0 "${sound[@]}" \
       -vf "scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=24,format=yuv420p" \
       -c:v libx264 -crf 18 -c:a aac -ar 48000 -ac 2 -shortest "$out"
     echo "file '$out'" >> list.txt
   done
   ffmpeg -v error -y -f concat -safe 0 -i list.txt -c copy rough-cut.mp4
   ```

   Change `1280:720` to the frame the user works in: `1080:1920` for vertical, `1280:536` for 2.39. `pad` keeps the whole frame with bars; to fill the frame, use `force_original_aspect_ratio=increase` and `crop=1280:720` instead of `pad`.

4. To shorten a clip, put `-ss <start> -t <seconds>` before `-i "$f"`.
5. Check the length with `ffprobe -v error -show_entries format=duration -of csv=p=0 rough-cut.mp4`, then tell the user where the file is and which films are in it, in order.

Keep the downloaded clips: ordering the same ones again on another day counts against the user's plan.
