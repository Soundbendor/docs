# Datasets available on the lab drive

Datasets the lab keeps in one shared, read-only collection, grouped by topic. This page lists what is held and links to each dataset's original source. It does not link to the files themselves. Lab members: ask for additions with `sb-request dataset`. See [Requesting papers, datasets and models](https://github.com/Soundbendor/docs/wiki/Requesting-Papers-Datasets-and-Models).

**Modalities** names the kinds of data in a dataset: audio, text, images, video, symbolic (scores and MIDI), tabular (annotation or rating tables), and physiological (EEG and similar). Many datasets combine several.

**Access:** *Open license* means the dataset's own license allows reuse with attribution or similar terms. *Research terms* means non-commercial, request-based or per-item terms, so read the source's terms before use. *Internal only* means the lab holds it under terms that do not allow sharing.

149 datasets in 12 categories.

Contents: [Audio and text (captions)](#audio-and-text-captions) · [Emotion](#emotion) · [Environmental sound and bioacoustics](#environmental-sound-and-bioacoustics) · [Images](#images) · [Lexicons](#lexicons) · [Music](#music) · [Noise](#noise) · [Singing](#singing) · [Speech](#speech) · [Symbolic music](#symbolic-music) · [Text](#text) · [Timbre and instruments](#timbre-and-instruments)

## Audio and text (captions)

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| AudioCaps | 51,308 audio captions keyed by YouTube id and start time, written by crowd workers for AudioSet clips (captions only, no audio). | 51k captions | CSV | Text | MIT (captions) | Open license | [link](https://audiocaps.github.io (Kim et al., NAACL 2019)) |
| Clotho v2.1 | 5,929 audio clips of 15 to 30 s from Freesound, each with five human-written captions, split into development, validation and evaluation sets. | 5,929 clips, 14 GB | WAV, CSV | Audio, text | Tampere Univ. non-commercial (captions), per-clip CC (audio) | Research terms | [link](https://zenodo.org/records/4783391 (Drossos et al., ICASSP 2020)) |
| LAION-Audio-630K (metadata) | Caption and metadata tables for the Audiostock and Epidemic Sound sound-effect subsets of LAION-Audio-630K (metadata only, no audio). |  | CSV | Text | Per-source | Research terms | [link](https://github.com/LAION-AI/audio-dataset) |
| MusicCaps | 5,521 ten-second music clips with expert text captions and aspect lists (mood words included). Captions only, audio is not included. | 4 MB | CSV | Text | CC BY-SA 4.0 | Open license | [link](https://huggingface.co/datasets/google/MusicCaps) |
| Song Describer | 1.1k human-written captions of 706 two-minute music tracks from MTG-Jamendo. | 706 tracks, 1.1k captions | MP3, CSV, TSV | Audio, text | Captions CC BY-SA 4.0, audio per-track Creative Commons | Open license | [link](https://zenodo.org/records/10072001 (Manco et al., 2023)) |
| WavCaps | About 400k audio clips with weakly labeled captions drawn from FreeSound, the BBC Sound Effects library, AudioSet strongly labeled subset and SoundBible. | ~400k clips, ~1 TB | FLAC, JSON | Audio, text | Academic use only, per-source licenses | Research terms | [link](https://huggingface.co/datasets/cvssp/WavCaps (Mei et al., 2023)) |

## Emotion

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| 1000 Songs (MediaEval 2013 Emotion in Music) | 1,000 Free Music Archive songs as 45 s clips and full songs, with per-song and continuous valence/arousal ratings for 744 of them. | 1,000 songs | MP3, CSV, PDF | Audio | Usage agreement: internal lab use only | Internal only | Soleymani et al., MediaEval 2013 Emotion in Music (Univ. of Geneva) |
| 4QAED | About 900 audio clips labeled with one of four emotion quadrants of the valence/arousal plane, with annotations and metadata. |  | MP3, CSV | Audio | Not recorded: check the source | Research terms | Panda et al., IEEE Trans. Affective Computing, 2018 |
| AMG 1608 | Valence/arousal annotations from 665 raters for 1,608 popular-music clips, with per-song means and song information. | 1,608 songs | MAT, CSV | Tabular | Not recorded: check the source | Research terms | Chen et al., ICASSP 2015 |
| CASD (Chordify Annotator Subjectivity Dataset) | Multiple chord annotations per track from different annotators, stored as JAMS files. | 79 files, 21 MB | JAMS | Symbolic | CC BY-NC-SA 4.0 | Research terms | Chordify / Utrecht University |
| Coimbra bi-modal and lyrics emotion sets | Four Coimbra (CISUC) sets: 133-clip audio and lyrics bi-modal set, 180/771 lyrics emotion set, 368 lyric sentences, and the 903-clip multi-modal MIREX-like mood set (audio, lyrics, MIDI). | about 2,000 files | MP3, XLS, TXT, MIDI | Audio, Text, Symbolic | Not stated | Research terms | [link](https://mir.dei.uc.pt/downloads.html (Panda, Malheiro and Paiva)) |
| DEAM (MediaEval Database for Emotional Analysis of Music) | 1,802 music excerpts with static and continuous valence/arousal annotations, plus audio features. | 1,802 songs | MP3, CSV | Audio | Not recorded: check the source | Research terms | Aljanaki, Yang and Soleymani, PLOS ONE 2017 |
| DEAP | Ratings and physiological recordings (EEG and peripheral) of 32 participants watching 40 one-minute music videos, with online ratings for 120 videos. | 32 participants, 120 videos | CSV, EEG files | Physiological | EULA required | Research terms | Koelstra et al., IEEE Trans. Affective Computing 2012 |
| Deezer Mood Detection (2018) | 18,644 Deezer songs with valence/arousal labels, audio previews and train/validation/test splits. | 18,644 songs | MP3, CSV | Audio | Not recorded: check the source | Research terms | Delbouys et al., ISMIR 2018 |
| Eerola, Friberg and Bresin 2013 emotional expression stimuli | 200 music stimuli with mean emotion ratings, a design matrix and release notes for a study of emotional expression in music. | 200 stimuli, 679 MB | WAV, CSV, PDF | Audio | Not recorded: check the source | Research terms | [link](https://doi.org/10.7910/DVN/IFOBRN (Harvard Dataverse)) |
| EMOPIA | Pop-piano clips labeled with four emotion quadrants of the valence-arousal plane (1,071 MIDI clips with song metadata and splits). Audio is not redistributed. | 0.1 GB | MIDI, CSV, JSON | Symbolic | CC BY 4.0 | Open license | [link](https://zenodo.org/records/5257995) |
| Emotify | 400 music clips with listener ratings of induced emotions in the GEMS categories. | 400 clips, 366 MB | MP3, CSV | Audio | Not recorded: check the source | Research terms | Aljanaki et al., Emotify |
| EmotioNotes | Orchestra program notes with emotion (valence/arousal/dominance) scores: 31,966 extracted notes plus 9,569 program OCR records with work metadata. | ~32k notes | JSON | Text | Note text from NY Phil archives (research use), metadata CC0, VAD lexicon CC BY-NC-ND 3.0 | Research terms | [link](https://doi.org/10.1007/978-3-031-90167-6_23 (Khanal and Donnelly 2025)) |
| Greek Audio Dataset | Greek music audio with mood labels and the accompanying paper. | 2,009 files, 19 MB | Audio, text, PDF | Audio, text | Not recorded: check the source | Research terms | Karydis, The Greek Audio Dataset, 2014 |
| HED (HLSD Emotion Dataset) | Last.fm and AllMusic mood tags and arousal/valence values for about 4,000 songs of the HLSD lead-sheet dataset (tags only). | about 4,000 songs | CSV | Tabular | Not stated | Research terms | [link](http://coconuts-palm-lab.com/EH/HED.zip) |
| Last.fm emotion dataset (ISMIR 2012) | Tags, labeled song lists and audio previews for classifying music into Angry, Happy and Relaxed moods. | 9,006 files, 3.3 GB | MP3, text | Audio, text | Not recorded: check the source | Research terms | Evaluation of Musical Features for Emotion Classification, ISMIR 2012 |
| Memo2496 | Music emotion recognition dataset with valence/arousal annotations, features and raw music data. | 2,496 tracks, 21 GB | Audio, CSV | Audio | Not recorded: check the source | Research terms | Memo2496 music emotion dataset |
| MER-Discourse | Raw social-media discussion data about songs (YouTube, Reddit, Twitter, SoundCloud) linked to music emotion datasets, with tweet tables. |  | BSON, CSV | Text | Platform terms apply; not shared outside the lab | Internal only | Beery and Donnelly 2024, https://doi.org/10.1007/978-3-031-44260-5_6 |
| MER-Lyrics | Lyrics for 22,821 songs of the Music Discourse corpus (AMG1608, DEAM, PMEmo, Deezer), plus a musiXmatch bag-of-words table. Copyrighted text; tables only are shareable. | 151 MB | Text, Parquet, CSV | Text, Tabular | Copyrighted; internal research only | Internal only | Music Discourse corpus; lyrics from Genius and musiXmatch |
| MER500 | Hindi film songs in five emotion classes (Devotional, Happy, Party, Romantic, Sad), about 10 s clips. | 494 clips | WAV, MP3 | Audio | Not stated | Research terms | [link](https://www.kaggle.com/datasets/makvel/mer500 (Makarand Velankar)) |
| MERGE | Music emotion recognition dataset in audio, lyrics and bimodal versions, each in balanced and complete variants. |  | MP3, TXT, CSV | Audio, text | Not recorded: check the source | Research terms | Louro et al., MERGE bimodal dataset, 2024 |
| MoodyLyrics | Song lyrics labeled Happy, Angry, Sad or Relaxed from affect lexicons (about 2,600 songs in the balanced set), with positive/negative and 4-quadrant (Last.fm tags, 2,000 songs) variants. | 3 variants | XLSX, CSV | Text | Not stated | Research terms | [link](https://softeng.polito.it/erion/ (Çano and Morisio 2017)) |
| MTG-Jamendo mood and theme | 18,486 full-length Jamendo tracks with 56 mood and theme tags (MTG autotagging subset). | 18,486 tracks, 185 GB | MP3, TSV | Audio | Per track (Creative Commons; not uniform) | Research terms | [link](https://github.com/MTG/mtg-jamendo-dataset (Bogdanov et al. 2019)) |
| MuVi-Sync | Music-video dataset with synchronized music features (chords, note density, loudness) and video features (scene, motion, semantic, emotion). | 7,493 files, 1 GB | Feature files | Audio, Video, Tabular | CC BY 4.0 | Open license | [link](https://zenodo.org/records/10057093) |
| NTWICM mood annotation | Mood annotations of music in ARFF format. | 464 KB | ARFF | Tabular | Not recorded: check the source | Research terms | NTWICM mood annotation |
| NY Phil Performance History | Every New York Philharmonic program from 1842 on: 15,083 programs, 77k work performances, with conductors and soloists. | 15,083 programs | JSON | Text | CC0 1.0 | Open license | [link](https://github.com/nyphilarchive/PerformanceHistory) |
| PMEmo 2019 | 794 popular-song chorus clips with static and dynamic valence/arousal annotations for 767 songs, EDA signals, comments, lyrics and acoustic features. | 794 clips, 1.5 GB | MP3, CSV, LRC | Audio, text | Research use, see release README | Research terms | [link](https://doi.org/10.1145/3206025.3206037 (Zhang et al., ICMR 2018)) |
| RAVDESS (audio only) | Acted emotional speech (1,440 recordings) and song (1,012 recordings) by 24 actors with intensity ratings. | 1.7 GB | WAV | Audio | CC BY-NC-SA 4.0 | Research terms | [link](https://zenodo.org/records/1188976) |
| SiTunes | Situational music recommendation dataset, held as music information tables. |  | CSV | Tabular | Not recorded: check the source | Research terms | Fan et al., SiTunes |

## Environmental sound and bioacoustics

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| AnuraSet | Neotropical frog and toad calls from passive acoustic monitoring: 94,990 recordings with weak and strong labels. | 94,990 clips | WAV, CSV | Audio | CC BY | Open license | [link](https://zenodo.org/records/8342596) |
| AudioSet | Google's labeled 10 s sound clips: about 22k balanced-training clips, strong labels, the 527-class ontology and VGGish embeddings for all splits. | ~22k clips, 527 classes | WAV, TFRecord, CSV | Audio | CC BY 4.0 (labels) | Open license | [link](https://research.google.com/audioset/) |
| Bengalese Finch Song Syntax | 1,572 song recordings of Bengalese finches and white-rumped munias. | 1,572 recordings | WAV | Audio | CC0 | Open license | [link](https://zenodo.org/records/5022578 (DOI 10.5061/dryad.6pt8g)) |
| Bird Song Metronomics | Data tables for a study of metronome-like timing in bird song (no audio). |  | XLS, CSV | Tabular | CC BY 4.0 | Open license | [link](https://zenodo.org/records/17842767) |
| BirdSet XCM | Bird song recordings from Xeno-canto (89,798 in the card; 89,795 on disk), 409 classes, for bird classification. | 89 GB | OGG, Parquet | Audio | CC BY-NC 4.0 (HF card); recordings keep their Xeno-canto licenses | Research terms | [link](https://huggingface.co/datasets/DBD-research-group/BirdSet) |
| BirdVox-DCASE-20k | 20,000 ten-second clips for bird/no-bird detection (audio only, labels are published with the DCASE 2018 task). | 20,000 clips | WAV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/1208080) |
| BirdVox-full-night | Six full-night recordings with annotations of nocturnal flight calls. | 6 recordings | FLAC, CSV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/1205569 (v3.0)) |
| Canary M1 2016 spring | 459 labeled songs of one domestic canary with syllable annotations. | 459 songs | WAV, CSV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/6521932 (v0.0.2)) |
| Emo-Soundscapes | 1,213 six-second soundscape clips (600 Freesound soundscapes and 613 mixes) ranked by perceived valence and arousal, plus the source clips. | 1,213 clips, 700 MB | WAV, CSV | Audio | Creative Commons clips, no dataset license stated | Research terms | Fan, Thorogood and Pasquier, ACII 2017, https://www.metacreation.net/projects/emo-soundscapes |
| ESC-50 | 2,000 five-second environmental recordings in 50 classes with five folds. | 2,000 clips, 50 classes | WAV | Audio | CC BY-NC 3.0 | Research terms | [link](https://github.com/karolpiczak/ESC-50) |
| FSD50K | Open Freesound-based sound event dataset: 40,966 development and 10,231 evaluation clips labeled with 200 AudioSet classes. | 51k clips, 200 classes | WAV, CSV | Audio | CC BY 4.0 (per-clip CC licenses in metadata) | Open license | [link](https://zenodo.org/records/4060432 (v1.0)) |
| HumBugDB | 9,295 mosquito wingbeat and background recordings with metadata. | 9,295 recordings | WAV, CSV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/4904800 (v0.0.1)) |
| InsectSet459 | 26,298 recordings of 459 species of crickets, grasshoppers, katydids and cicadas with train, validation and test splits. | 26,298 recordings, 151 GB | MP3, WAV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/18554693 (v1.1)) |
| LabSounds (birds) | Bird song recordings (65 clips in the manifest) from the British Library collection, via Wikimedia Commons. | 12 MB | OGG, CSV | Audio | Per file (see manifest) | Research terms | [link](https://commons.wikimedia.org/ (British Library)) |
| ML4BL zebra finch | 887 zebra finch song recordings with similarity judgments and pickled data files. | 887 recordings | WAV, CSV, pickle | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/5545872 (v1.0)) |
| PNW dawn chorus | 1,575 dawn-chorus soundscapes from California, Oregon and Washington with wild-bird annotations. | 1,575 recordings | WAV, TSV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/10252138 (v1_4)) |
| TAU Urban Acoustic Scenes 2019 Openset | Ten-second urban acoustic scene clips: 14,400 development, 7,200 evaluation and 1,200 leaderboard. | 22,800 clips | WAV | Audio | Tampere University license: non-commercial research and education | Research terms | DCASE 2019 Task 1C, Tampere University (Zenodo) |
| TweetyNet 3 canaries | 11,401 canary song recordings from three birds with syllable annotations and spectrogram/label matrices. | 11,401 recordings, 221 GB | WAV, MAT, NPZ, CSV | Audio | CC0 | Open license | [link](https://zenodo.org/records/5956980 (DOI 10.5061/dryad.xgxd254f4)) |
| UrbanSound8K | 8,732 urban sound clips of up to 4 s in 10 classes with 10 folds. | 8,732 clips, 10 classes | WAV | Audio | CC BY-NC 4.0 | Research terms | [link](https://zenodo.org/records/1203745 (v1.0.0)) |
| Zebra finch vocal activity (ETH) | One example recording of a singly housed male zebra finch with vocalization annotations. | 1 recording | WAV, XLSX | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/18402361) |

## Images

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| BeeMachine Part-whole | 7,716 bumble bee field photos of 160 Bombus species with part masks (background, abdomen, head, thorax) and COCO annotations. | 7,716 images, 460 MB | JPG, PNG, CSV, COCO JSON | Images | MIT (annotations), photo copyright stays with photographers | Research terms | [link](https://huggingface.co/datasets/KDDResearch/BeeMachine_Partwhole_Dataset (cites Spiesman et al. 2021)) |
| Food-101 | 101,000 food images in 101 classes (75,750 train, 25,250 test). | 101k images, 101 classes | JPEG, TXT, JSON | Images | See license agreement, rights remain with image owners | Research terms | [link](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/) |
| Food-201 (segmentation masks) | 12,093 pixel masks (9,654 train, 2,439 test) with multilabel annotations for Food-101 photos. | 12,093 masks | PNG, CSV, TXT | Images | CC BY 4.0 (annotations), photos under Food-101 terms | Open license | [link](https://storage.googleapis.com/food201/food201.zip) |
| FoodSeg103 | 7,118 food image and segmentation mask pairs over 103 ingredient classes (4,983 train, 2,135 test). | 7,118 pairs | JPEG, PNG, JSON | Images | Not recorded: check the source | Research terms | [link](https://huggingface.co/datasets/EduardoPacheco/FoodSeg103) |
| FoodX-251 | 251 fine-grained food classes: 118,475 train, 11,994 validation and 28,377 test images. | 158,846 images | JPEG, CSV, TXT | Images | Non-commercial research and education, image distribution prohibited | Research terms | [link](https://github.com/karansikka1/iFood_2019) |
| iNaturalist Bombus (US) | Research-grade US iNaturalist observations of Bombus with Creative Commons photos: 611,397 observations and 1.4 million photos with metadata. | 611k observations, 1.4M photos, 168 GB | CSV, JPG, PNG | Images | Per photo (CC0, BY, BY-SA, BY-NC, BY-NC-SA, BY-ND, BY-NC-ND) | Research terms | [link](https://www.inaturalist.org (iNaturalist API and open-data bucket)) |
| ISIA Food-500 | 500 food categories with 399,726 images and retrieval and split metadata. | 399,726 images | Images, TXT, XLSX | Images | Not recorded: check the source | Research terms | [link](https://doi.org/10.1145/3394171.3414031) |
| Pinned and Bee Wing images | 9,412 images at 480x480: pinned specimens of 20 bee species and wing images of 18 species. | 9,412 images, 552 MB | JPG, XLSX | Images | Not recorded: check the source | Research terms | [link](https://github.com/brianspiesman/Pinned-and-BeeWing-images (Spiesman et al., PLOS ONE 2024)) |
| UEC-Food256 | 256 food classes with 31,395 images and per-image bounding boxes. | 31,395 images | JPEG, TXT | Images | Not recorded: check the source | Research terms | [link](https://foodcam.mobi/dataset256.html) |
| UECFoodPixComplete | Food photos with manual pixel masks: 9,000 training and 1,000 test pairs. | 10,000 pairs | JPEG, PNG, TXT | Images | Not recorded: check the source | Research terms | [link](https://mm.cs.uec.ac.jp/uecfoodpix/) |
| VegFru | 160,731 images of 200 vegetable and 92 fruit classes with taxonomy and split files. | 160,731 images | Images, TXT, CSV | Images | Not recorded: check the source | Research terms | [link](https://github.com/ustc-vim/vegfru) |

## Lexicons

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| ANEW (manual only) | Affective Norms for English Words: only the manual is held, not the word list. |  | PDF | Text | Research use, request from CSEA | Research terms | Bradley and Lang 1999, NIMH CSEA |
| Extended ANEW (Warriner et al.) | Valence, arousal and dominance norms for about 13,900 English lemmas. | ~13.9k words | CSV | Text | CC BY-NC-ND | Research terms | Warriner, Kuperman and Brysbaert 2013, Behavior Research Methods |
| MPQA subjectivity lexicon | Subjectivity and polarity lexicon of English words. |  | CSV | Text | GPL | Open license | Wilson et al. 2005, Univ. of Pittsburgh MPQA |
| NRC Affect Intensity Lexicon | Intensity scores for four emotions on English words. |  | TXT | Text | NRC terms (research) | Research terms | Mohammad 2018 |
| NRC Emotion Lexicon (EmoLex) | About 14k English words labeled with eight emotions and two sentiments. | ~14k words | TXT | Text | NRC terms (research) | Research terms | Mohammad and Turney 2013 |
| NRC SCL-NMA | Sentiment composition lexicon of negators, modals and adverbs. |  | TXT | Text | NRC terms (research) | Research terms | Kiritchenko and Mohammad 2016 |
| NRC SCL-OPP | Sentiment composition lexicon of opposing-polarity phrases. |  | TXT | Text | NRC terms (research) | Research terms | Kiritchenko and Mohammad 2016 |
| NRC SemEval-2015 Twitter lexicon | SemEval-2015 Task 10E Twitter sentiment lexicon plus negators. |  | TXT | Text | NRC terms (research) | Research terms | Kiritchenko, Zhu and Mohammad 2014 |
| NRC VAD Lexicon | Valence, arousal and dominance scores for 20k English words. | 20k words | TXT | Text | NRC terms (research) | Research terms | Mohammad 2018 |

## Music

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| Automatic Practice Logging | One month of a pianist's practice, cut automatically by a silence gate into 621 recordings. | 621 recordings | OGG, MP3, PNG | Audio | Public Domain Mark 1.0 | Open license | Internet Archive item Automatic_Practice_Logging (R. M. Winters, 2016) |
| Expert-Novice Piano Evaluations | Amateur piano recordings (83) with alignments, rated by expert instructors and novice raters, with written comments and player skill levels. For computer-aided feedback. | 83 recordings, 803 evaluations | WAV, CSV | Audio | CC BY-NC-SA 4.0 | Research terms | [link](https://zenodo.org/records/8392772 (Jiang, ISMIR 2023)) |
| FMA small + metadata | 8,000 thirty-second clips in 8 balanced genres, with metadata for the full 106k-track Free Music Archive. | 8,000 clips | MP3, CSV | Audio | Metadata CC BY 4.0, audio per-track Creative Commons | Research terms | [link](https://github.com/mdeff/fma (Defferrard et al., ISMIR 2017)) |
| MagnaTagATune | 25,863 clips of 29 s with 188 binary tags. | 25,863 clips | MP3, CSV | Audio | CC BY-NC-SA | Research terms | [link](https://mirg.city.ac.uk/codeapps/the-magnatagatune-dataset (Law et al., ISMIR 2009)) |
| MazurkaBL | Score-aligned loudness, beat and expressive markings for Chopin mazurkas (the 2,000 recordings are not included). | 2,438 files | Text, XML, CSV | Symbolic, Tabular | CC BY 4.0 (Zenodo; repo not checked) | Open license | [link](https://github.com/katkost/MazurkaBL; https://zenodo.org/records/1290763) |
| Mellodee-DB | Two-part melody database (ISMIR 2004 DB and a personal DB), 131 files. Source and terms not yet recorded. | 131 files, 78 MB | Not recorded | Audio, Symbolic | Not recorded | Research terms | Not recorded |
| Melody Extraction (ADC2004 and MIREX05) | Melody-extraction evaluation excerpts with frame-level reference melodies, from the ISMIR 2004 contest and MIREX 2005. | 33 excerpts | WAV, TXT | Audio | Not recorded: check the source | Research terms | ISMIR 2004 Audio Description Contest (Gomez et al.), https://www.ee.columbia.edu/~dpwe/LabROSA/projects/melody/ |
| MUSDB18 7-second excerpts | 7 s excerpts of the 144 MUSDB18 tracks, each with six stems (mixture, vocals, drums, bass, other, accompaniment). | 144 tracks, 864 WAVs | WAV | Audio | CC BY 4.0 (Zenodo record) | Open license | [link](https://zenodo.org/records/3270814) |
| MusicNet | 330 classical recordings with over 1M note labels (onset, offset, instrument, metric position) and aligned MIDI. | 330 recordings, 11 GB | WAV, CSV, MIDI | Audio, Symbolic | CC BY 4.0 | Open license | [link](https://zenodo.org/records/5120004) |
| PianoVAM | Piano performances by Advanced, Intermediate and Beginner pianists (107 daily-practice performances) with synchronized audio, video, hand skeleton, MIDI and fingering labels. | 51 GB | WAV, MP4, MIDI, TSV, JSON | Audio, Video, MIDI, Hand pose, Fingering | CC BY-NC 4.0 (HF card; Zenodo says CC BY 4.0) | Research terms | [link](https://huggingface.co/datasets/PianoVAM/PianoVAM_v1 (Zenodo 17811429)) |
| RWC-MDB-I-notes | Note-level index of RWC-MDB-I: a time span in each original WAV for every note. No audio copied. | 12 MB | CSV | Tabular, Symbolic (index) | RWC terms (same as RWC-MDB-I) | Research terms | RWC-MDB-I (Goto et al.) |
| URMP | 44 multi-track chamber pieces (duets to quintets) with synchronized audio, video, scores and note-level annotations. | 12 GB | WAV, MP4, MIDI, PDF, TXT | Audio, Video, Symbolic, Annotations | CC0 1.0 (Dryad) | Open license | [link](https://datadryad.org/dataset/doi:10.5061/dryad.ng3r749) |

## Noise

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| MUSAN | About 109 hours of speech, music and noise for data augmentation. | ~109 h | WAV | Audio | CC BY 4.0 | Open license | [link](https://www.openslr.org/17/ (Snyder, Chen and Povey 2015)) |

## Singing

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| VocalSet | 10.1 hours of 20 professional singers performing 17 techniques on five vowels (scales, arpeggios, long tones, excerpts). | 10.1 h, 20 singers | WAV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/1442513 (Wilkins et al., ISMIR 2018)) |
| Xiqu Voices | Chinese opera singing recordings with lyrics in Chinese, modern Mandarin and English, genre, role type and emotion tags: 52 songs, 119 recordings, 20 singers. | 4.0 h | WAV, YAML, CSV | Audio, text | Per source dataset (CC BY-NC-SA, CC BY-NC) | Research terms | Compiled from the Singing Voice Audio Dataset (C4DM, Queen Mary) and the Jingju a cappella Singing Dataset part 1 (MTG-UPF) |

## Speech

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| Common Voice 27.0 (10 languages) | Crowd-sourced read speech for ten languages (en, es, fr, ja, zh-CN, zh-HK, yue, th, sv-SE, yo). |  | MP3, TSV | Audio | CC0 1.0 | Open license | Mozilla Data Collective |
| Common Voice 7.0 Single Word Target Segment | Spoken digits 0 to 9, "yes" and "no" in 34 languages, 84 hours validated. | 188,263 files, 18 GB | MP3, TSV | Audio | CC0 1.0 | Open license | Mozilla Data Collective |
| Jaisin 2016 speech-to-song stimuli | Audio supplement of a speech-to-song illusion study in five languages: foils, induction and stimulus clips. | 14 files, 10 MB | MP3 | Audio | CC BY 4.0 | Open license | [link](https://doi.org/10.3389/fpsyg.2016.00662 (Jaisin et al., Frontiers in Psychology 2016)) |
| LibriVox (selected chapter) | One public-domain audiobook chapter: Carroll, Alice's Adventures in Wonderland, chapter 1. | 1 file, 13 min | MP3 | Audio | Public domain (LibriVox) | Open license | [link](https://archive.org/details/alices_adventures_1003) |
| Multilingual Spoken Words Corpus (MSWC) | Spoken keywords in 50 languages: 340k keywords and 23.4M one-second clips aligned from Common Voice. | 23.4M clips, 50 languages | Opus (tarballs) | Audio | CC BY 4.0 | Open license | [link](https://huggingface.co/datasets/MLCommons/ml_spoken_words (Mazumder et al., NeurIPS 2021)) |
| Speech Commands (v0.01 and v0.02) | One-second recordings of spoken command words: 30 words from about 1,881 speakers (v0.01) and 35 words from about 2,618 speakers (v0.02). | 64,727 + 105,835 clips | WAV | Audio | CC BY 4.0 | Open license | [link](https://arxiv.org/abs/1804.03209 (Warden 2018)) |

## Symbolic music

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| Aria-MIDI | Transcribed solo-piano MIDI from public recordings with composer, genre and performer metadata. | 1,142,478 MIDI (README lists 1,186,253) | MIDI, JSON | Symbolic | CC BY-NC-SA 4.0 | Research terms | [link](https://huggingface.co/datasets/loubb/aria-midi) |
| ASAP | 222 scores and 1,068 performances of piano music (92 hours) with beat, downbeat, time and key annotations, as MIDI and MusicXML. Audio comes from MAESTRO. | 1,302 MIDI files | MIDI, MusicXML, JSON | Symbolic | CC BY-NC-SA 4.0 (repo; Zenodo says CC BY 4.0) | Research terms | [link](https://github.com/fosfrancesco/asap-dataset (Foscarin et al. 2020)) |
| ATEPP | About 1,000 hours of automatically transcribed expressive piano performances by 49 pianists across 25 composers, with scores for part of the set and YouTube links. | 11,677 tracks | MIDI, MusicXML, CSV | Symbolic | CC BY 4.0 | Open license | [link](https://zenodo.org/records/7182820 (Zhang et al. 2022)) |
| AugmentedNet | Source code, corrected Roman numeral annotations and processed data (hdf5) of the AugmentedNet RN network. The original source corpora are not in this copy (empty submodule folders). | 49 MB | PY, MXL, TSV, HDF5 | Symbolic | MIT | Open license | [link](https://github.com/napulen/AugmentedNet (Nápoles López et al. 2021)) |
| Bach10 | Ten Bach chorales played by violin, clarinet, saxophone and bassoon, each instrument recorded separately, with note annotations. | 10 pieces | WAV, MIDI, MAT | Audio, symbolic | Not recorded: check the source | Research terms | Duan and Pardo 2010, Univ. of Rochester |
| Batik-plays-Mozart | Roland Batik's performances of 12 complete Mozart sonatas (36 movements) recorded on a Bösendorfer, with note-level alignments to the New Mozart Edition scores and harmony, cadence and phrase annotations. Audio not included. | 36 performances | MIDI, MusicXML, match files | Symbolic | CC BY-NC-SA 4.0 (repo; Zenodo says CC BY 4.0) | Research terms | [link](https://github.com/huispaty/batik_plays_mozart (arXiv 2309.02399)) |
| BPSD-v2 | First movements of Beethoven's 32 piano sonatas as aligned score, MIDI, MusicXML and audio versions. | 4,108 files, 2.1 GB | MusicXML, MIDI, audio | Symbolic, Audio | CC BY 3.0 | Open license | [link](https://zenodo.org/records/12783403) |
| ChoCo | Harmony (chord) annotations from 18 chord sources, standardized to Harte notation (JAMS). | 157,463 files, 0.5 GB | JAMS, text | Symbolic (harmony) | Mixed: most CC BY 4.0, three subsets CC BY-NC-SA 4.0 | Research terms | [link](https://zenodo.org/records/7706751) |
| Classical Piano MIDI Page (piano-midi.de) | 685 MIDI sequences of classical piano pieces by 24 composers, with MP3 and OGG renderings. | 1,404 files | MIDI, MP3, OGG | Symbolic, audio | CC BY-SA 3.0 Germany | Open license | [link](http://www.piano-midi.de (Bernd Krueger)) |
| DCML ABC (Beethoven string quartets) | Annotated Beethoven string quartets with harmonies, chords and measures. |  | MuseScore, TSV | Symbolic | CC BY-NC-SA 4.0 | Research terms | [link](https://github.com/DCMLab/ABC (Neuwirth et al. 2018)) |
| DCML Distant Listening Corpus | 2,801 annotated scores with harmony annotations from 47 DCML corpora (Bach, Beethoven, Chopin, Debussy, Schubert and others). | 47 corpora, 2,801 scores | MuseScore, TSV | Symbolic | CC BY-NC-SA 4.0 | Research terms | [link](https://github.com/DCMLab) |
| DCML Mozart piano sonatas | Annotated Mozart piano sonatas with harmonies, chords and measures. |  | MuseScore, TSV | Symbolic | CC BY-NC-SA 4.0 | Research terms | [link](https://github.com/DCMLab/mozart_piano_sonatas (Hentschel et al. 2021)) |
| DCML-Bach-Chorales | Bach chorales engraved in MuseScore 3, parsed with ms3 (conversion errors noted by the authors). | 2,172 files | MuseScore 3, TSV | Symbolic | CC0 1.0 | Open license | [link](https://zenodo.org/records/8364931) |
| GansemanDB128 | Alignment and source-separation test database: 1,408 MIDI files and 2,816 WAV renderings, plus generation code. | 1,408 MIDI, 2,816 WAV | MIDI, WAV | Symbolic, audio | CC BY 3.0 (included code keeps its own licenses) | Open license | Ganseman, ISMIR 2010 |
| GiantMIDI-Piano | 10,855 piano MIDI transcriptions of classical piano recordings from YouTube, with composer and title metadata. | 10,855 MIDI | MIDI, CSV | Symbolic | CC BY 4.0 | Open license | [link](https://github.com/bytedance/GiantMIDI-Piano (Kong et al.)) |
| Haydn-Op20-harmony | Harmonic analysis annotations for Haydn String Quartets Op. 20 (harm syntax, 1.1-alpha). | 75 files | TSV, text | Symbolic (harmony) | CC BY 4.0 | Open license | [link](https://zenodo.org/records/1095630) |
| IMSLP orchestral scores | Public-domain orchestral scores in PDF organized by composer. |  | PDF | Symbolic | Public domain (per-score IMSLP terms) | Research terms | IMSLP |
| KernScores (selection) | 530 Humdrum kern files of Haydn, Mozart, Beethoven, Bach, Vivaldi and others. | 530 files | Humdrum kern | Symbolic | Free for research and education, no open license stated | Research terms | [link](https://github.com/musedata and https://github.com/craigsapp) |
| Lakh MIDI clean_midi | 17,256 MIDI files of 2,199 artists, named by artist and song. | 17,256 files | MIDI | Symbolic | CC BY 4.0 (dataset) | Open license | [link](https://colinraffel.com/projects/lmd/ (Raffel 2016)) |
| MAESTRO (v3.0.0 MIDI, v2.0.0 audio + MIDI) | About 200 hours of piano performances recorded on Disklavier pianos, as MIDI in v3.0.0 and as audio with aligned MIDI in v2.0.0. | ~1,280 performances, ~200 h | MIDI, WAV, CSV, JSON | Symbolic, audio | CC BY-NC-SA 4.0 | Research terms | [link](https://magenta.tensorflow.org/datasets/maestro (Hawthorne et al. 2019)) |
| MAJEPPA | Amateur and mixed-skill piano performances from YouTube, paired with scores and labeled by expertise and recording context. | 5,657 MIDI (4,672 performances, 985 scores) | MIDI, Parquet, CSV | Symbolic | Other (mixed; see README) | Research terms | [link](https://huggingface.co/datasets/kkwsts/MAJEPPA-Dataset) |
| MAPS | MIDI Aligned Piano Sounds: piano audio (isolated notes, chords, pieces) from nine software and Disklavier setups, with aligned MIDI and note annotations. | 107,973 files, 51 GB | WAV, MIDI, TXT | Audio, Symbolic | CC BY-NC-SA 2.0 | Open license | [link](https://zenodo.org/records/18160555 (Emiya et al.)) |
| NES-MDB (MIDI) | 5,278 MIDI files of Nintendo Entertainment System game music with train/validation/test splits. | 5,278 files | MIDI | Symbolic | Not recorded: check the source | Research terms | Donahue et al., NES Music Database, 2018 |
| OpenEWLD | 502 public-domain lead sheets (melody, chords, lyrics) extracted from the Enhanced Wikifonia Leadsheet Dataset. | 502 lead sheets | MusicXML, TXT, CSV | Symbolic, text | Scores public domain, code MIT, Discogs metadata CC0, SecondHandSongs metadata CC BY-NC 3.0 | Research terms | [link](https://github.com/00sapo/OpenEWLD (Simonetta et al.)) |
| OpenScore Lieder | 1,462 art songs (Lieder, melodies, English songs) as MuseScore and MusicXML with roman-numeral analyses. | 1,462 songs | MuseScore, MusicXML | Symbolic | CC0 1.0 | Open license | [link](https://github.com/OpenScore/Lieder) |
| OpenScore String Quartets | 644 string-quartet movements from 54 composers with MuseScore, MusicXML and PDF scores and parts. | 644 movements | MuseScore, MusicXML, PDF | Symbolic | CC0 1.0 | Open license | [link](https://github.com/OpenScore/StringQuartets) |
| PDMX | About 250k public-domain MusicXML scores from MuseScore with MIDI, PDF and metadata. | ~250k scores | MusicXML, MIDI, PDF, CSV | Symbolic | CC0 / public domain (per score) | Open license | [link](https://zenodo.org/records/15571083 (Long et al., ICASSP 2025)) |
| PERiScoPe | Aligned score and performance MIDI pairs (46,473 pairs) from 1,499 performers, combining ASAP and ATEPP pairs with web-collected and transcribed performances. | 46,473 pairs | MIDI, NPY, CSV | Symbolic | CC BY-NC-SA 4.0 | Research terms | [link](https://huggingface.co/datasets/SyMuPe/PERiScoPe (Borovik et al., SyMuPe)) |
| Pianist8 | 412 solo-piano MIDI files by eight pianists (Bethel, Clayderman, Einaudi, Hancock, Hillsong, Hisaishi, Ryuichi, Yiruma). | 412 files | MIDI | Symbolic | Other-open (Zenodo), see README | Research terms | [link](https://zenodo.org/records/5089279) |
| Saarland Music Data (SMD) | 50 piano pieces as MIDI with matching MP3 recordings. | 50 pieces | MIDI, MP3 | Symbolic, audio | Not recorded: check the source | Research terms | [link](http://resources.mpi-inf.mpg.de/SMD/ (Müller et al. 2011)) |
| Schubert-Winterreise | Scores, lyrics, chord, key and structure annotations for the 24 songs of Winterreise (only 2 of 9 audio sets included). | 2,317 files, 0.5 GB | Image, MIDI, text, annotations | Symbolic, Text | CC BY 3.0 | Open license | [link](https://zenodo.org/records/10839767) |
| TAVERN | Theme and variations: 27 Mozart and Beethoven sets with phrase segmentation and Roman numeral and chord-function labels, as Humdrum kern and MusicXML. | about 5,500 kern files | Humdrum kern, SIBELIUS, MusicXML, MIDI | Symbolic | CC BY-SA 4.0 | Open license | [link](https://github.com/jcdevaney/TAVERN (Devaney et al. 2015)) |
| VGMIDI | 3,850 unlabeled and 204 labeled piano MIDI arrangements of video-game music, with valence/arousal annotations. | 4,054 pieces | MIDI, CSV | Symbolic | No license file in repository | Research terms | [link](https://github.com/lucasnfe/vgmidi (Ferreira and Whitehead, ISMIR 2019)) |
| Vienna 4x22 Piano Corpus | Piano performance corpus with scores, performances and note alignments. |  | MIDI, match files | Symbolic | Not recorded: check the source | Research terms | Goebl et al., Vienna 4x22 Piano Corpus |
| When in Rome | Meta-corpus of about 2,000 functional (Roman numeral) harmonic analyses of about 1,500 works, in several formats with scores in MusicXML and MuseScore. | about 2,000 analyses | RNTXT, JSON, MXL | Symbolic | CC BY-SA 4.0 (new analyses); scores keep their own terms | Research terms | [link](https://github.com/MarkGotham/When-in-Rome (Gotham et al. 2023)) |
| YM2413-MDB | 669 FM-synthesized video game songs as MIDI and audio with multi-label emotion and beat annotations. | 669 songs, 13 GB | MIDI, WAV, VGM | Audio, Symbolic | CC BY 4.0 | Open license | [link](https://zenodo.org/records/7520537 (Choi and Jeon, ISMIR 2022)) |

## Text

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| EmoLit | 200,000 literary passages with multi-label emotion annotations (160,000 train, 20,000 validation, 20,000 test) plus 727 gold-standard rows. | 200k passages | TSV | Text | CC BY-SA 4.0 | Open license | Rei et al., EmoLit |
| MoodyCorpus | Song lyrics from Million Song Dataset songs: about 90 million tokens, non-English removed, tokenized. | 492 MB | Text | Text | Not stated in README | Research terms | [link](https://labrosa.ee.columbia.edu/millionsong/) |
| SemEval-2016 Stance | Tweets labeled with target, stance (favor, against, none) and sentiment: 2,914 train and 1,956 test. | 4,870 tweets | CSV | Text | Research use, tweet text subject to Twitter terms | Research terms | Mohammad et al., SemEval-2016 Task 6 |

## Timbre and instruments

| Dataset | Description | Size | Format | Modalities | License | Access | Source |
|---|---|---|---|---|---|---|---|
| 200 Drum Machines | 7,371 one-shot WAVs from 200 drum machines, plus other formats as published. | 7,476 files, 403 MB | WAV, AIFF, MP3 | Audio | Not recorded: check the source | Research terms | [link](http://hexawe.net/mess/200.Drum.Machines) |
| AudioCommons Timbre (timbral models development set) | Development stimuli and ratings for the AudioCommons timbral models (boominess, brightness, depth, hardness, reverb, roughness, sharpness). |  | WAV, text | Audio | Not recorded: check the source | Research terms | AudioCommons project, Univ. of Surrey (Pearce et al.), Zenodo |
| CBFdataset | Chinese bamboo flute performances: 80 recordings with 167 annotation files covering isolated techniques and full pieces. | 80 WAVs | WAV, CSV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/5744336 (Wang et al.)) |
| Good-sounds | Single notes and scales from 12 instruments rated for sound quality, recorded with multiple microphones. | 16,310 WAVs, 20 GB | WAV, JSON | Audio | Not recorded: check the source | Research terms | [link](https://zenodo.org/records/820937 (Romani Picas et al. 2015, MTG-UPF)) |
| Guitar Style Dataset | 549 guitar recordings with matching videos across 9 playing techniques, with scores and authors' code. | 549 recordings | WAV, video, MuseScore | Audio, video | Code MIT, no separate data license found | Research terms | [link](https://github.com/magcil/guitar_style_dataset) |
| IRMAS | 6,705 three-second training excerpts labeled with the predominant instrument in 11 classes, plus 2,874 testing excerpts (3 parts) with instrument labels. | 9,579 clips | WAV, TXT | Audio | CC BY-NC-SA 4.0 | Research terms | [link](https://zenodo.org/records/1290750 (Bosch et al. 2012)) |
| McGill University Master Samples (MUMS) | Commercial sample library of single notes, techniques and glissandi for orchestral and other instruments. | 6,546 WAVs, 13 GB | WAV | Audio | Commercial license, lab-internal research only | Internal only | Opolko and Wapnick, McGill University |
| NSynth | 305,979 four-second single notes with pitch, velocity, instrument family and source labels (289,205 train, 12,678 valid, 4,096 test). | 305,979 notes | WAV, JSON | Audio | CC BY 4.0 | Open license | [link](https://magenta.tensorflow.org/datasets/nsynth (Engel et al. 2017)) |
| OpenMIC-2018 | 20,000 ten-second excerpts with crowd-sourced labels for 20 instrument classes, with VGGish features. | 20,000 clips | OGG, CSV | Audio | CC BY 4.0 | Open license | [link](https://github.com/cosmir/openmic-2018 (Humphrey et al. 2018)) |
| Orchidea SOL multiphonics | Woodwind multiphonic samples with Orchidea analysis databases. | 940 WAVs, 886 MB | WAV | Audio | Not recorded: check the source | Research terms | Ircam Orchidea sound database add-on (https://www.orch-idea.org) |
| Orchidea SOL tam-tam | Tam-tam samples with Orchidea analysis databases. | 48 WAVs, 182 MB | WAV | Audio | Not recorded: check the source | Research terms | Ircam Orchidea sound database add-on (https://www.orch-idea.org) |
| Orchidea SOL viola da gamba | Viola da gamba samples tuned to A415 with Orchidea analysis databases. | 1,148 WAVs, 1.5 GB | WAV | Audio | CC BY 4.0 (credit Kristina Wolfe) | Open license | Kristina Wolfe (Univ. of Huddersfield) for Orchidea |
| RWC Musical Instrument Sound Database (RWC-MDB-I-2001) | 3,544 recordings of 50 instruments, each a chromatic run of single notes by playing style and dynamic. | 3,544 files | WAV | Audio | Commercial RWC license held by the lab, no redistribution | Internal only | Goto et al., RWC Music Database (AIST), ISMIR 2003 |
| TinySOL | 2,913 isolated instrument notes from the Orchidea SOL set (Ircam) with metadata. | 2,913 notes | WAV, CSV | Audio | CC BY 4.0 | Open license | [link](https://zenodo.org/records/3685367 (Cella et al. 2020)) |
| University of Iowa Musical Instrument Samples | Chromatic runs of orchestral instruments and guitar at several dynamics. | 1,535 files, 14 GB | AIFF, WAV | Audio | Free for any use without restriction (credit UIowa EMS) | Open license | [link](https://theremin.music.uiowa.edu/MIS.html) |
