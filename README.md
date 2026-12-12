<h1 align="center">Valeneo</h1>

<p align="center">
  Life sciences, software and systems.<br>
  Microbiology and bioinformatics by training, tools for the desktop by habit.
</p>

<p align="center">
  <a href="https://valeneo.space"><img alt="valeneo.space" src="https://img.shields.io/badge/site-valeneo.space-0b0b0c?style=flat-square"></a>
  <a href="https://repository.valeneo.space"><img alt="apt repository" src="https://img.shields.io/badge/apt-repository.valeneo.space-0b0b0c?style=flat-square"></a>
</p>

## What I build

| Project | What it is |
| --- | --- |
| **[Aurora Plugin](https://github.com/Valeneo/aurora-plugin)** | A dark, minimal video player with a self-sorting, Netflix-style library, running on the VLC engine. Linux first, Windows and macOS in progress. |
| **[releases](https://github.com/Valeneo/releases)** | A signed apt and rpm package repository for my software. Binaries live on GitHub Releases; the repository only indexes them. |
| **[Presentation-ML](https://github.com/Valeneo/Presentation-ML)** | A small, laptop-sized recreation of published HIV drug-resistance machine-learning studies, on public data. |

## Install Aurora on Debian or Ubuntu

```sh
sudo install -d /etc/apt/keyrings
curl -fsSL https://repository.valeneo.space/valeneo.gpg | sudo tee /etc/apt/keyrings/valeneo.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/valeneo.gpg] https://repository.valeneo.space stable main" | sudo tee /etc/apt/sources.list.d/valeneo.list
sudo apt update && sudo apt install aurora-plugin
```

## Find me

- Portfolio, research and CV: **[valeneo.space](https://valeneo.space)**
- Packages and downloads: **[repository.valeneo.space](https://repository.valeneo.space)**

<sub>Repositories on this account that are forks of other people's work (desktop shells, dotfiles, utilities) are kept for my own setup and are credited to their authors.</sub>
