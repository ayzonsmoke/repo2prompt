<div align="center">

<a href="https://ayzonsmoke.github.io/repo2prompt/"><img src="./logo.svg" width="60" alt="Repo2Prompt"></a>

# Repo2Prompt

Turn a public GitHub repo or a local folder into a single Markdown prompt.

**[Open Repo2Prompt ↗](https://ayzonsmoke.github.io/repo2prompt/)**　 • 　[Download ZIP](https://github.com/ayzonsmoke/repo2prompt/archive/refs/heads/main.zip)　 • 　[Report an issue](https://github.com/ayzonsmoke/repo2prompt/issues/new)

[![Open the live Repo2Prompt editor](./preview.png)](https://ayzonsmoke.github.io/repo2prompt/)

<a href="https://ayzonsmoke.github.io/repo2prompt/#explain"><img src="./explain.svg" width="32%" alt="Explain a project"></a>
<a href="https://ayzonsmoke.github.io/repo2prompt/#review"><img src="./review.svg" width="32%" alt="Review the code"></a>
<a href="https://ayzonsmoke.github.io/repo2prompt/#test"><img src="./test.svg" width="32%" alt="Plan tests"></a>

</div>

## How to use it

1. Paste a public **owner/repository** or GitHub homepage URL, or choose **Local folder**.
2. Filter the file list and check the files to include. **Select matches** adds every matching path. **Clear** deselects everything.
3. Pick Explain, Review, Test or write your own instructions. **Build prompt** reads the selected files. Review the preview before copying or downloading Markdown.

### What gets included

The GitHub importer reads the default branch at a specific commit. The initial selection includes up to 12 eligible files totaling 100 KB. The viewer lists up to 10,000 supported files, with a limit of 300 KB per file and 150 files or 2 MB per prompt. The token estimate uses about four characters per token. It varies by model and language.

Generated directories, many binary formats and some common secret file names are skipped. This is a filename filter. Check the preview for secrets and instructions from untrusted sources before sharing it with any AI service.

### Privacy and network

Public imports contact api.github.com and raw.githubusercontent.com. GitHub limits anonymous requests and may truncate very large trees. Local folder contents are processed in your tab. No model or account is connected.

## Run locally

Extract the ZIP, open a terminal in the project folder and run **python -m http.server 8080 --bind 127.0.0.1**. Visit [localhost:8080](http://localhost:8080/). There is no build step. The app stores only the theme preference in local storage.

## More browser tools

[BlurIt](https://ayzonsmoke.github.io/blurit/) · [LocalDrop](https://ayzonsmoke.github.io/localdrop/)

Third-party notices are in [NOTICE.txt](./NOTICE.txt).
