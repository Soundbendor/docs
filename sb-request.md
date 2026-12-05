# Requesting papers, datasets and models (`sb-request`)

The lab keeps one shared, checked copy of the papers, datasets and pretrained models that many projects use:

| Collection | Where | What's in it |
| --- | --- | --- |
| Paper library | `/nfs/guille/eecs_research/soundbendor/library/` | PDFs + clean BibTeX, one folder per topic |
| Datasets | `/nfs/guille/eecs_research/soundbendor/datasets/` | original datasets, one folder per category |
| Models | `/nfs/guille/eecs_research/soundbendor/models/` | Hugging Face and PyTorch model caches, plus other weights |

These folders are **read-only** for lab members: you can read and copy everything, but you can't change it. That way
one accidental edit can't silently break everyone else's experiments. To add something, you **file a request** with
`sb-request`. A steward checks it, files it in the right place with proper metadata, and tells you where it went.
Most requests are handled within minutes; they wait in a queue if the stewards are offline.

- [Setup](#setup)
- [Quick start](#quick-start)
- [Papers](#papers)
- [Datasets](#datasets)
- [Models](#models)
- [Checking on a request](#checking-on-a-request)
- [FAQ](#faq)

## Setup

`sb-request` runs on any OSU HPC node where the research share is mounted (submit nodes included). Add the lab's
`bin` folder to your `PATH` once:

```bash
echo 'export PATH=/nfs/guille/eecs_research/soundbendor/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
sb-request --version
```

Built-in help is always there:

```bash
sb-request help            # overview
sb-request help paper      # full reference for one kind (also: sb-request paper --help)
```

## Quick start

```bash
# a paper by DOI, for your thesis
sb-request paper 10.1109/TASLP.2021.3120633 --project my-thesis

# a dataset from Zenodo
sb-request dataset https://zenodo.org/records/1234567 --name "GuitarSet 1.1" --license CC-BY-4.0 \
    --human-subjects no --project my-thesis

# a model from Hugging Face
sb-request model Qwen/Qwen3-8B --purpose "lyrics emotion tagging for my thesis"

# what happened to my requests?
sb-request status
```

Every command accepts `--dry-run`: it checks everything and shows what would be requested, without queuing anything.
If what you ask for is already in the collection, `sb-request` tells you its path right away and queues nothing.

## Papers

```
sb-request paper ITEM [ITEM ...] [--project NAME] [--category CAT] [--needed-by DATE] [--note TEXT] [--dry-run]
```

Each `ITEM` can be any of these, mixed freely. The type is detected automatically.

| Item | Example | What happens |
| --- | --- | --- |
| a PDF | `~/Downloads/smith2023.pdf` | checked (must be a real PDF), then copied into the library's intake folder. You can delete yours afterwards. |
| a folder | `~/papers/` | every PDF in it, including subfolders |
| a DOI | `10.1145/3123456.789`, `doi:10.1145/...`, `https://doi.org/10.1145/...` | the steward fetches it |
| an arXiv ID | `2401.01234`, `arXiv:2401.01234v2`, `https://arxiv.org/abs/2401.01234` | the steward fetches it, and the published version if there is one |
| a link | `https://aclanthology.org/2023.acl-long.1.pdf` | the steward fetches it |
| a `.bib` file | `refs.bib` | every entry with a `doi =` or `eprint =` field |
| a text list | `wanted.txt` | one item per line (DOIs, arXiv IDs, links or paths); `#` starts a comment |

| Option | Meaning |
| --- | --- |
| `--project NAME` | what the papers are for (thesis, repo, course). Recommended: it tells us who uses what. |
| `--category CAT` | a suggested topic folder: `acoustics`, `education`, `emotion`, `environmental`, `evolutionary`, `health`, `mir`, `ml`, `perception`, `singing`, `speech`, `symbolic`, `synthesis`, `timbre`, `vision`. The steward decides; leave it out if unsure. |
| `--needed-by DATE` | a deadline, e.g. `2027-01-15` |
| `--note TEXT` | anything the steward should know |
| `--dry-run` | check only |

**Paywalled papers.** The steward fetches papers only from legal open-access sources. If there's no open copy,
`sb-request status` says so and gives you an OSU library link. Download the PDF through it with your OSU login,
then send the file with `sb-request paper file.pdf`.

**What you get.** Each paper is filed as `library/<category>/<citekey>.pdf` with a matching `.bib`. Keys look like
`smith2023learning` (first author, year, first word of the title). The library keeps the **published version** of a
paper rather than a preprint whenever it can. All entries are in `library/library.bib`, and the Soundbendor Zotero
group mirrors the metadata (one collection per topic). Find a paper's PDF path in the Zotero item's *Extra* field.

```bash
sb-request paper arXiv:2306.05284 https://aclanthology.org/2023.acl-long.1.pdf --needed-by 2027-01-10
sb-request paper ~/thesis/refs.bib --project my-thesis --dry-run
sb-request paper ~/Downloads/*.pdf --project timbre-thesis --category timbre
```

## Datasets

```
sb-request dataset SOURCE --name NAME --license LICENSE --human-subjects yes|no [options]
```

`SOURCE` is one of:

| Source | Example | What happens |
| --- | --- | --- |
| a link | `https://zenodo.org/records/1234567` | the steward downloads it on the cluster |
| a DOI | `10.5281/zenodo.3371780` | the same |
| an upload in intake | `datasets/intake/my-recordings/` | for data you made or found yourself. Upload it first, check it's complete, then run the command. Nothing is copied: running it tells the steward the upload is **finished**, and records file counts and sizes. |
| another path | `/nfs/guille/eecs_research/soundbendor/<you>/drums_v2` | accepted only if the `soundbendor` group can read all of it; otherwise you're told what to fix |

Required options:

| Option | Meaning |
| --- | --- |
| `--name NAME` | the dataset's published name and version (`"MTG-Jamendo 1.0"`), or a short descriptive name for your own data |
| `--license LICENSE` | as published (`CC-BY-4.0`, `MIT`, `"research only"`, `"custom (see URL)"`), `lab-internal` for data made in the lab, or `unknown` |
| `--human-subjects yes\|no` | does it contain recordings of people, ratings or answers by people, physiological signals, or other personal data? If **yes**, also give `--irb` and/or `--consent`; the request then waits for Patrick's approval. |

Other options: `--category`, `--approx-size`, `--project` (or `--purpose`), `--needed-by`, `--creator` (who made it,
when and how: required for `lab-internal` data), `--irb`, `--consent`, `--note` (subsets, splits, languages),
`--anyway` (request even though a matching dataset seems to exist), `--dry-run`.
Run `sb-request help dataset` for the full reference.

**Uploading to intake.** Upload with group access so the steward can collect your files:

```bash
umask 007     # before copying; or afterwards:
chmod -R g+rwX /nfs/guille/eecs_research/soundbendor/datasets/intake/my-recordings
```

**What you get.** The steward verifies and extracts the data, files it as `datasets/<category>/<Name>/`, adds a row
with its license to the category README, and removes the intake copy. `sb-request status` shows the final path.

```bash
sb-request dataset 10.5281/zenodo.3371780 --name "MTG-Jamendo" --license CC-BY-NC-SA-4.0 \
    --human-subjects no --category music --note "audio-low (mp3) only"
sb-request dataset datasets/intake/vocal-takes/ --name "Vocal takes 2026" --license lab-internal \
    --human-subjects yes --irb "IRB-2025-0123" --consent "lab research only" --creator "J. Doe, 2026, Zoom H5"
```

## Models

```
sb-request model <repo-id | URL> --purpose "what it's for" [options]
```

| Argument / option | Meaning |
| --- | --- |
| `<repo-id \| URL>` | a Hugging Face repo id (`Qwen/Qwen3-8B`), a huggingface.co link (a `/tree/<rev>` link sets the revision), or a download URL for other weights (GitHub release, Zenodo) |
| `--purpose TEXT` | required: your project and what you'll use the model for |
| `--revision REV` | a commit, tag or branch to pin (default: today's `main`) |
| `--needed-by DATE` | a deadline |
| `--files PAT ...` | only files matching these patterns, e.g. `'*.safetensors' 'config.json'` |
| `--pickle-ok` | also install `.bin`/`.pt` weights when `.safetensors` exist (skipped by default) |
| `--dry-run` | check only |

**Using installed models.** Point your jobs at the shared caches and turn on offline mode. Loading from the
read-only folder fails without `HF_HUB_OFFLINE=1`:

```bash
export HF_HOME=/nfs/guille/eecs_research/soundbendor/models/hf
export TORCH_HOME=/nfs/guille/eecs_research/soundbendor/models/torch
export HF_HUB_OFFLINE=1
```

The list of installed models is in `/nfs/guille/eecs_research/soundbendor/models/README.md`.

**Gated models** (Llama, Gemma, Stable Audio, ...) are never installed in the shared folder, because each person
accepts the license individually. Accept it on huggingface.co and download with your own token into your own space,
e.g. `HF_HOME=/nfs/hpc/share/$USER/hf`. Never put a token in a shared folder.

**While you wait.** If you need a model this minute, download it into your own scratch
(`export HF_HOME=/nfs/hpc/share/$USER/hf`). Once `sb-request status` shows it installed, switch to the shared copy at
the same revision with `HF_HUB_OFFLINE=1`, and delete your scratch copy.

```bash
sb-request model openai/whisper-large-v3-turbo --needed-by 2027-01-15 --purpose "ASR baseline"
sb-request model https://zenodo.org/records/1234567 --purpose "pretrained beat tracker"
```

## Checking on a request

```bash
sb-request status              # your requests
sb-request status ID           # one request, with all its details
sb-request status --all        # everyone's
sb-request cancel ID           # withdraw a request that is still queued
```

| State | Meaning |
| --- | --- |
| `queued` | waiting for a steward |
| `done` | filed; the paths are listed under the request |
| `needs_you` | the steward needs something from you, e.g. a PDF it couldn't get, or an answer; the message says what |
| `refused` | not added; the message says why (for example a gated model) |
| `failed` | something went wrong on our side; the steward will follow up |

## FAQ

**Can I still copy things into the shared folders myself?** No. They're read-only except the intake folders. Use
`sb-request`; it's usually faster than sorting things in by hand anyway.

**I need a different version or a subset of a dataset that's already there.** Use `--anyway` and say what you need
in `--note`.

**Who sees my request?** The stewards and the lab. Requests record your username and the time.

**Something's wrong with a paper, dataset or model in the collection** (wrong PDF, bad labels, a broken file).
Tell Patrick, or file a request with a `--note` describing the problem. Please don't work around it silently:
others are probably using the same copy.
