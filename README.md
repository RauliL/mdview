# mdview

GTK application which does nothing but renders [Markdown] document onto the
screen, using [WebKit]. [highlight.js] is used for code syntax highlighting.

## Usage

If you want display contents of a file called `filename.md`, just type:

```bash
mdview filename.md
```

If you want to read Markdown document from standard input, use `-` instead of
filename:

```bash
cat filename.md | mdview -
```

## Requirements

- [GTKmm] 4.0
- [WebKitGTK] 6.0
- [hoedownmm] (handled by CMake)

## How to build

Before compilation you need to install required dependencies as well as C++20
compiler and [CMake] if you do not have them installed already. On Ubuntu
systems this seems to do the trick:

```bash
sudo apt install build-essential cmake libwebkitgtk-6.0-dev libgtkmm-4.0-dev
```

Then you can proceed to compile the actual executable. This can be done with:

```bash
mkdir build
cd build
cmake ..
make
```

And you should have `mdview` binary available in the `build` directory.

## How to install

After the executable has been compiled, you can install it to your system like
this:

```bash
sudo make install
```

## Keyboard shortcuts

| Key      | Action                       |
| -------- | ---------------------------- |
| \^F or / | Search                       |
| \^O      | Open another file            |
| \^Q      | Quit                         |
| h        | Scroll left                  |
| j        | Scroll down                  |
| k        | Scroll up                    |
| l        | Scroll right                 |
| n        | Go to next search result     |
| N        | Go to previous search result |

[Markdown]: https://en.wikipedia.org/wiki/Markdown
[WebKit]: https://webkit.org/
[highlight.js]: https://highlightjs.org/
[GTKmm]: https://gtkmm.org
[WebKitGTK]: https://webkitgtk.org
[hoedownmm]: https://github.com/RauliL/hoedownmm
[CMake]: https://cmake.org
