# A-J Mäki, PhD
Welcome to my personal website! This site showcases my life; data-nerd work stuff, academic projects, and my lifelong researcher mentality.

🌐 **Visit the live site**: [anahill.github.io](https://anahill.github.io/ "my personal website")  
Built with [GitHub Pages](https://pages.github.com/) using the [Merlot theme](https://github.com/pages-themes/merlot)

## 📂 Site Structure
- 🛠️ **[Work Portfolio](https://anahill.github.io/work.html)** – Projects and professional work. With a hunch on data nerd stuff 🤓.
- 👨‍🔬 **[Academic Portfolio](https://anahill.github.io/academic.html)** – Research and academic achievements, lifelong researcher.
- 📝 Check out my blog posts **[here](https://anahill.github.io/blog/)** — 🚨 fair warning 🤓, topics are often in data nerd territory! 😉 

## 🔧 Updating publications
Publications are kept in [_data/publications.bib](_data/publications.bib) and converted to [_data/publications.yml](_data/publications.yml), which the site reads. After editing the `.bib` file, regenerate the `.yml` and commit both.

One-time setup (local virtual environment; `bibtexparser` must stay below 2.0 because the script uses the 1.x API):
```bash
python -m venv .venv
.venv/Scripts/python -m pip install "bibtexparser<2" pyyaml latexcodec
```

Run the conversion from the repo root (the script uses relative paths, so it has to run inside `_data`):
```bash
(cd _data && ../.venv/Scripts/python convert_bib_to_yaml.py)
```
