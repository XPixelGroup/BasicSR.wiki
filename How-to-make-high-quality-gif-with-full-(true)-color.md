We usually use GIF ([wiki](https://en.wikipedia.org/wiki/GIF)) for **animations** to show the subtle image difference. It allows a single image to reference its own palette of up to **256** different colors chosen from the 24-bit RGB color space, resulting in color display issues. 

However, it is possible for true color images. A GIF image can include multiple image blocks, each of which can have its own 256-color palette, and the blocks can be tiled to create a complete image. 

<p align="center">
  <img height="200" src="https://upload.wikimedia.org/wikipedia/commons/a/aa/SmallFullColourGIF.gif">
</p>

## gifski
[`gifski`](https://gif.ski/) is a GIF encoder written by Kornel Lesiński, using the above technique. It produces animations with about 1000-3000 colors per frame.

### Intall in Ubuntu
[source codes](https://github.com/ImageOptim/gifski)

1. [install Rust](https://www.rust-lang.org/en-US/install.html) - `curl https://sh.rustup.rs -sSf | sh`. The `cargo` bin is in `~/.cargo/bin`.
2. Clone [`gifski` repo](https://github.com/ImageOptim/gifski)
3. In the cloned directory, run `~/.cargo/bin/cargo build --release`. The final bin file is in `xxx/gifski/target/release/gifski`.

### Usage
- help: `./gifski -h`
- command example: `./gifski -o output_name.gif --fps 3 --quality 100 input/*.png`

## Other sources
- [Lossy GIF compresor](https://kornel.ski/lossygif)
- Use HTML5 Video instead of GIF, but github markdown cannot support it now.
    - [Converting GIF to Vieo](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/replace-animated-gifs-with-video/)
    - [Use HTML5 Video](https://www.elegantthemes.com/blog/resources/how-to-use-html5-video-to-create-animated-gifs-at-smaller-file-sizes)