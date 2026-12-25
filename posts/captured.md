# Captured?

Know more about the photo before you believe it

## Why

It is getting harder to tell if a photo or video online shows the real world. People believe fakes and dismiss real photos. If nobody can tell reporting from propaganda, journalism becomes useless.

Checking takes time, so few people do it. Captured? is a browser extension that finds evidence in seconds, without interrupting your scrolling.

## How it works

Each photo and video gets a small label with an estimate: **captured or generated**. Click it to see more.

- **Proof of capture**: shown only when a camera's digital signature proves it took the photo. Most photos have none, which does not make them fake.
- **Estimate**: always shown, even when the answer is "unclear". It is a guess, not proof.
- **Sources**: pages with the same or a similar photo or video, on a scale from "says it's fake" to "says it's real".

## Example

You see a video of extreme snow, said to be from Russia. It has no proof of capture, and the estimate is "unclear". You click and find an article calling it AI-generated, a news outlet reporting it as real, and a similar video from another angle. Each links to its source.

## Sources

A source can be any page online: news, fact checks, posts, comments. The closest matches come first, and both "fake" and "real" views appear near the top. Between similar matches, the order depends on how many websites link to the source, or on likes for posts and comments.

Captured? does not say which sources to trust. You decide.

It answers one question: captured or generated? [Referensee](/referensee) shows how others frame a story.

## Hard problems

- **Proving a photo was captured** (early): no open method works for all photos.
  - [C2PA](https://c2pa.org/) is an open standard for signed photo history. Extensions can read it, but uploading or resizing a photo often removes it.
  - Some [Sony](https://pro.sony/en_HU/authenticity) cameras also record depth, which helps reveal a photo of a screen. Only professional organisations can run the full check.
  - [Apple Reference Image](https://security.apple.com/blog/apple-reference-image/) signs photos at the sensor on iPhone 18 Pro. I found no way for an extension to check the signature.
  - Captured? would start with C2PA and add other methods when extensions can check them.
- **Estimating captured or generated** (unreliable): in [a test of 16 open detectors](https://arxiv.org/abs/2602.07814), the best averaged 75% accuracy. "Unclear" has to be a common answer.
- **Finding the same or a similar photo** (partly solved): [Google Cloud Vision](https://cloud.google.com/vision/docs/detecting-web) finds pages with matching images. [Google's fact-check search](https://developers.google.com/fact-check/tools/api/reference/rest) finds fact checks from an image. Social media is harder to search. For video, search with still frames.
- **Ordering sources** (solvable): [Common Crawl](https://commoncrawl.github.io/cc-webgraph-statistics) publishes open data on links between websites. It ranks websites, not single pages, so posts and comments need likes instead. Likes are easy to fake.
- **Reading what a source says** (untested): a language model decides if a page calls the photo fake or real, and quotes the sentence. A page that only shows the photo takes no position.
- **Privacy** (open): check signatures on your device, and search for sources only when you click. I don't know if the estimate can run on your device.

## Similar tools

- [InVID-WeVerify](https://edmo.eu/disinformation-tool/verification-plugin-invid-weverify-veraai/): image search, video frames and image forensics
- [C2PA Content Credentials](https://chromewebstore.google.com/detail/c2pa-content-credentials/mjkaocdlpjmphfkjndocehcdhbigaafp): reads signed photo history

