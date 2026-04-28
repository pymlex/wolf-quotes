# Wolf Quotes Dataset ETL

## Overview

This dataset contains 95k Russian wolf quotes. The original raw 340 MB file was found in the [neurovolk repository](https://github.com/cotheq/neurovolk). The goal of this project is to split that stream into individual quotes, remove exact duplicates, filter near-duplicates at the character level, and save the result as a clean CSV ready for reuse.

After splitting, the dataset contains `2,323,394` raw quote fragments. Exact deduplication leaves `100,545` unique quotes. MinHash and LSH filtering removes another `5,599` near-duplicates, and the final dataset contains `94,946` quotes. Here is the quote length distribution after the whole processing:

![output_21_0](https://cdn-uploads.huggingface.co/production/uploads/6957bafe54c6b170be4df9cb/l8aY7J5uplY1K8wHE41d_.png)

## Deduplication

The first filtering step removes rows that match character for character. Only the first occurrence is kept, which preserves the original order of the source file. Many quotes are not identical, but still represent the same text with tiny changes: punctuation, whitespace, line breaks, spelling variants, or one or two altered words. These are removed with MinHash and Locality-Sensitive Hashing.

Each quote is converted into character n-grams and represented by a MinHash signature. Similar texts tend to have similar signatures, so LSH returns a small set of candidate neighbors for each quote. That makes the search much cheaper. The filtered groups are merged with DSU. If quote A is close to B, and B is close to C, all three end up in the same component, so only one representative is kept.
