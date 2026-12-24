# Lab 02 Report

## NumPy vs. Python

NumPy: 0.00814 s. Python loop: 2.73164 s. NumPy was 336x faster.

## EDA findings

| title | num_tokens | num_sentences | num_entities | num_nouns | sentiment_polarity | sentiment_subjectivity |
|---|---|---|---|---|---|---|
| Top 10 AI Tools That Will Transform Your Content Creation in 2025 | 1188 | 47 | 24 | 321 | 0.229 | 0.584 |
| LimeWire AI Studio Review 2023: Details, Pricing & Features | 1723 | 65 | 103 | 420 | 0.219 | 0.574 |
| Top 10 AI Tools in 2023 That Will Make Your Life Easier | 1480 | 52 | 39 | 331 | 0.197 | 0.436 |
| Top 10 AI Content Generator & Writer Tools in 2022 | 1319 | 63 | 89 | 271 | 0.215 | 0.565 |

Polarity ranges from 0.197 to 0.229; mean subjectivity is 0.540. The strongest correlation is between num_sentences and num_entities (r = 1.00). With 4 articles this is indicative only.

Figure reading: all four polarity scores are mildly positive and close together (0.197 to 0.229), so these posts do not differ much in tone. Sentences and entities rise together in the pair plot, but with four points this is not evidence of a general relationship. TF-IDF is led by content, ai and tool, which matches the blog's subject; limewire ranks high because one article is about that product.

## TF-IDF

Top terms: content, ai, tool, month, limewire, creators, tools, plan, features, makes.

## Exercise 1: parsing

| url | parsed | reason |
|---|---|---|
| https://techncruncher.blogspot.com/2025/01/top-10-ai-tools-that-will-transform.html | True |  |
| https://techncruncher.blogspot.com/2023/12/limewire-ai-studio-review-2023-details.html | True |  |
| https://techncruncher.blogspot.com/2023/01/top-10-ai-tools-in-2023-that-will-make.html | True |  |
| https://techncruncher.blogspot.com/2022/11/top-10-ai-content-generator-writer.html | True |  |
| https://techncruncher.blogspot.com/2022/09/cj-affiliate-ultimate-guide-to.html | False | block found but only 0 <p> tags; text is not in paragraphs |
| http://googlesystem.blogspot.com/2022/01/bring-back-youtube-dislikes.html | True |  |
| https://blog.chromium.org/2009/11/hello-open-source-developers-would-you.html | False | no div with class 'post-body entry-content'; post-body divs found: ['post-body'] |

## Exercise 3

4 articles are a small, non-random sample, and a KDE over them mostly reflects the bandwidth. Show the raw values with median and range, and collect a larger sample.

## Exercise 4: stop words

Only present when stop words are kept: and, as, can, for, in, is, it, of, that, the, to, with, you, your. Very common function words take top places because of their high frequency; IDF cannot push them down much in a corpus this small. Removing them leaves more content words.

## Home assignment

| source | sentiment_polarity | noun_density |
|---|---|---|
| CrunchHype | 0.1882 | 0.2437 |
| Google OS | 0.1318 | 0.2002 |

![Comparison](figures/source_comparison.png)

sentiment_polarity: CrunchHype minus Google OS = +0.0564, p = 0.173 (could easily be chance). noun_density: CrunchHype minus Google OS = +0.0435, p = 0.002 (unlikely to be chance alone).

With about ten articles per blog, only large differences can be detected. The blogs also differ in topic, author and publication years, so any difference cannot be attributed to one cause, and these posts are not a random sample.