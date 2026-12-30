# swayamgpt.github.io

The source of my portfolio, live at **https://swayamgpt.github.io/**.

It is plain HTML, CSS and JavaScript, with no framework and no build step.

## Structure

```
index.html            the main page: work, experience, stack, about and contact
work/autocode.html    AutoCode case study
work/demandos.html    DemandOS case study
assets/case.css       styles for the case studies
assets/               CV, logo and link-preview images
```

The main page keeps its own styles and scripts inside `index.html`. It supports light and dark themes.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
