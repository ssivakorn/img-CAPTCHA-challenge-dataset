# Image CAPTCHA Dataset

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?logo=opensourceinitiative&logoColor=white)](LICENSE)
![reCAPTCHA](https://img.shields.io/badge/reCAPTCHA-700%20challenges-brightgreen.svg?logo=google&logoColor=white)
![Facebook](https://img.shields.io/badge/Facebook-200%20challenges-brightgreen.svg?logo=facebook&logoColor=white)

> Archived copy of the original project page, maintained by the author.
> Originally published at <https://www.cs.columbia.edu/~suphannee/captcha/>.
>
> The datasets are hosted on Zenodo: <https://zenodo.org/records/21612742>.

This page contains part of our **images** CAPTCHA challenge dataset which is collected during our experiment for the project, [I Am Robot: (Deep) Learning to Break Semantic Image CAPTCHAs](https://ssivakorn.github.io/papers/sivakorn.eurosp2016.recaptcha.pdf). The work was developed at [Network Security Lab](http://nsl.cs.columbia.edu/), [Columbia University](http://www.cs.columbia.edu/) and presented and published at [EuroS&P 2016](http://www.ieee-security.org/TC/EuroSP2016) and [Black Hat Asia 2016](https://www.blackhat.com/asia-16/briefings.html#im-not-a-human-breaking-the-google-recaptcha).

**Collaborators:** Suphannee Sivakorn, Jason Polakis and Angelos D. Keromytis.

**Copyright and License:**
All code and documentation copyright the project collaborators and Network Security Lab at Columbia University, New York, NY, USA. CAPTCHA images copyright the CAPTCHA services associated. The project released under [MIT License](LICENSE).

## Intended Use
This dataset is published for research purposes — including CAPTCHA robustness/security research, accessibility research, and academic study of visual challenge design. It is not intended for use in building or operating automated systems that solve image CAPTCHA challenges to defeat bot-detection in production (e.g. account creation abuse, scraping, spam). Such use is likely to violate Google's reCAPTCHA, related image CAPTCHA services and general Terms of Service regardless of this dataset's license, and is outside the intended use of this release.


## Google reCaptcha Image Dataset

This dataset contains **700 CAPTCHA challenges** (7,000 images) collected from [Google reCaptcha](https://www.google.com/recaptcha/) version 1.0 (early - mid 2015). One challenge contains 10 images i.e., one example image and nine candidate images, and instruction text for human. Here is an example:

<p align="center"><img width="420" src="images/ex_img_captcha_recapt.png" alt="Example Google reCaptcha image challenge"></p>

### Dataset Format

One folder is for one challenge set which contains:

- 1 example image file: `samp_[number].png`
- 9 candidate images file: `cand_[number].png`
- 1 challenge screenshot image file: `full.png`
- 1 information (about the challenge) file: `info.txt`

The `info.txt` holds useful information about the challenge and the images in the set including annotated tags and scores from deep learning services (please refer to our paper for more information), challenge description (instruction) and keyword (hint). The file is written in [json](https://en.wikipedia.org/wiki/JSON) format style.

In addition, we provide correct responses for these challenge sets, which is located in file named `correct_responses.txt` at the top level of the archive. These are responses that were answered by human. The file is pipe-separated (no spaces around the separator) and starts with a comment header line:

```
# captcha_set|answers|comments
[challenge set name]|[candidate number answers]|[comments]
```

Here is an example:

```
accounts.snapchat.com_2015-04-25_23-14-30|2,8,9|
```

where `accounts.snapchat.com_2015-04-25_23-14-30` is challenge set name, and 2,8,9 are the correct candidate numbers i.e., `cand_2.png`, `cand_8.png`, `cand_9.png`. The third `comments` field is usually empty.

### Download

The link to download is here: [recapt_offline.tar.gz](https://zenodo.org/records/21612742/files/recapt_offline.tar.gz?download=1) (513 MB, MD5 `30a0e6cf637b0849dda05f5e83b790e8`).

---

## Facebook CAPTCHA Image Dataset

This dataset contains **200 CAPTCHA challenges** from [Facebook image CAPTCHA](https://www.facebook.com/notes/facebook-security/an-explanation-of-captchas/36280205765/) during early - mid 2015. One challenge contains candidate 12 images and an instruction. Here is an example:

<p align="center"><img width="600" src="images/ex_img_captcha_fb.png" alt="Example Facebook image CAPTCHA challenge"></p>

### Dataset Format

This dataset follows the same layout as the [Google reCaptcha Image Dataset](#google-recaptcha-image-dataset) — one folder per challenge set, plus a top-level `correct_responses.txt` in the same pipe-separated format — with two differences:

- 12 candidate images per challenge, saved as **`cand_[number].jpg`** (JPEG, not PNG)
- no example image (`samp_[number].png`); Facebook challenges do not include one

So one challenge folder contains:

- 12 candidate images file: `cand_[number].jpg`
- 1 challenge screenshot image file: `full.png`
- 1 information (about the challenge) file: `info.txt`

### Download

The link to download is here: [fb_offline.tar.gz](https://zenodo.org/records/21612742/files/fb_offline.tar.gz?download=1) (145 MB, MD5 `1b100ff18b66f985c75984a7929d9f4d`).

---

## Labeled CAPTCHA Images

This dataset contains **3,000 images** from Google reCaptcha version 1.0 same as above. However all images in this set are labeled by human accordingly to the reCAPTCHA available categories at that time. Since they are labeled, they are useful for training purpose. An image which does not belong to any category or unclear to be identified, is labeled as "unclear".

### Dataset Format

All files are saved in `.png` extension, and named as the following format:

```
[MD5hashvalue]_[label].png
```

e.g., `fe7d3d349b44cca3e7704a103fafa55f_soup.png`, `ff059aff88fb0caf2e6d2ecc2d5a73b7_pizza.png`, `f2c5949b07823513b656d3623acc9ccc_unclear.png`. where the *MD5hashvalue* is the MD5 128-bit hash value in the hexadecimal digits of the image and the *label* is the label of the image.

### Download

The link to download is here: [img_labeled_3000.tar.gz](https://zenodo.org/records/21612742/files/img_labeled_3000.tar.gz?download=1) (73 MB, MD5 `5e20b4422fdf4ea4785ac39b8de6841a`).

---

## Citation

If you use this dataset, please cite:

> S. Sivakorn, J. Polakis and A. D. Keromytis, "I Am Robot: (Deep) Learning to
> Break Semantic Image CAPTCHAs," *2016 IEEE European Symposium on Security and
> Privacy (EuroS&P)*, 2016, pp. 388-403, doi: 10.1109/EuroSP.2016.37.

```bibtex
@inproceedings{sivakorn2016iamrobot,
  author    = {Sivakorn, Suphannee and Polakis, Jason and Keromytis, Angelos D.},
  title     = {I Am Robot: (Deep) Learning to Break Semantic Image CAPTCHAs},
  booktitle = {2016 IEEE European Symposium on Security and Privacy (EuroS\&P)},
  pages     = {388--403},
  year      = {2016},
  publisher = {IEEE},
  doi       = {10.1109/EuroSP.2016.37}
}
```
