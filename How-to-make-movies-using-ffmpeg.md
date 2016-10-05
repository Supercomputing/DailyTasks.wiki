1. convert images files to `png` or `tga` format using the following Bash script
    ```
    #!/bin/sh

    dir=frames
    old_format=ppm
    new_format=png

    for f in `ls -rt $dir/*ppm`; do
        output=$(echo $f | sed s/ppm/png/)
        echo $output
        convert $f $output
    done
    ```

2. use `ffmpeg` to make a movie (assuming all the input images are at folder `try1`)
    ```
    ffmpeg -i try1/hello_000%02d.png -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" -f mp4 -vcodec libx264 -pix_fmt yuv420p out.mp4
    ```
    note: `-vf "scale=trunc(iw/2)*2:trunc(ih/2)*2"` is to make sure the input image size is divisible by 2, 
    otherwise `ffmpeg` will quit. (see: http://stackoverflow.com/questions/20847674/ffmpeg-libx264-height-not-divisible-by-2)

Steven(Yuhang) Wang (updated: 10/05/2016)
