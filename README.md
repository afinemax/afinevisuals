
# afinevisuals

I'm [Maxwell A. Fine](https://afinemax.github.io/afinemax1/), a PhD researcher at McGill University studying fast radio bursts (FRBs) and radio astronomy.

The visualizations in this repository are created in `python` using `manim`, originally developed by Grant Sanderson (aka [3Blue1Brown](https://www.youtube.com/@3blue1brown)), and `matplotlib`.

If you would like a custom visualization, modifications to an existing one, alternative colours, different formats, or removal of my copyright watermark (©), please feel free to contact me! My email can be found on the sidebar of my [GitHub profile](https://github.com/afinemax).

---

### Featured Visualization — Cold Plasma Dispersion

https://github.com/afinemax/afinevisuals/blob/main/cold_plasma_dispersion/cold_plasma_dispersion.mp4

*The frequency-dependent propagation of a short radio pulse through a cold plasma.*

---

## Table of Contents

| Visualization | Description |
|---|---|
| [Cold Plasma Dispersion](https://github.com/afinemax/afinevisuals/tree/main/cold_plasma_dispersion) | Frequency-dependent propagation of radio light through a cold plasma. |

---

## Converting MP4s to GIFs

GIFs (`.gif`) are often preferable to MP4s (`.mp4`) in presentations because they support automatic playback and seamless looping. However, GIFs are considerably larger than MP4s, making them difficult to host on GitHub. You can also email me directly for a `.gif` version if one is not already uploaded here.

As such, I have primarily uploaded the MP4 versions of my animations. These can easily be converted to GIFs using [FFmpeg](https://ffmpeg.org/).

### Continuous looping

The animation automatically restarts upon completion.

```bash
ffmpeg -i input.mp4 -vf "fps=20,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 output.gif
```

### Play once and freeze on the final frame

The animation plays once and retains the final frame (in compatible presentation software).

```bash
ffmpeg -i input.mp4 -vf "fps=20,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop -1 output.gif
```

### Reducing the GIF file size

If the resulting GIF is too large (e.g. Google Slides has a 50 MB image size limit), you can reduce the frame rate and resolution:

```bash
ffmpeg -i input.mp4 -vf "fps=15,scale=1280:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 output.gif
```

### Adjustable parameters

| Parameter | Description |
|---|---|
| `fps=20` | Frame rate (frames per second). |
| `-loop 0` | Loop indefinitely. |
| `-loop -1` | Play once and retain the final frame. |
| `scale=1280:-1` | Set the width to 1280 pixels while preserving the aspect ratio. |
| `palettegen` and `paletteuse` | Improve colour fidelity during GIF conversion. |

Replace `input.mp4` and `output.gif` with your desired filenames.
