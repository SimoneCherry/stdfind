# stdfind

Search the C++ standard library by what you want to do. Each entry shows the header, C++ version, a before/after picture and an example.

## Run
Open `index.html` in a browser. There is no build step and there are no dependencies.

## Publish with GitHub Pages
Push to GitHub, then go to Settings → Pages → Deploy from a branch → `main` / root.

## Add an entry
In `index.html`, add `~~~` after the last entry in `RAW`, then:

    std::name|<header>|C++17|Category|search words
    One or two sentences.
    v: 1 2 => v: 2 1
    example code (any number of lines)

Do not use backticks or `${` inside an entry.
