---
# English version of _posts/2026-12-20-sample-post.md (same file name). Sample: delete with it.
title: "[Sample] Filtering near-duplicate documents with MinHash"
summary: A sample post for judging the layout, with a heading, code, a figure, a list and math.
---

> This is a **sample** post for checking the blog layout. Delete it before publishing real posts.

When you train a language model on large web crawls, near-identical documents that appear many times make the model memorise them. This post walks through the basic flow for finding similar documents quickly with MinHash and LSH.

## The flow

![Documents are split into shingles, signed with MinHash, then bucketed with LSH to find candidate pairs](/assets/blog/2026-12-20-sample-post/pipeline.svg)
*Figure 1. From documents to candidate duplicate pairs*

1. Turn each document into a set of shingles of length $$k$$.
2. Build a MinHash signature with many hash functions.
3. Split the signature into bands, put them in LSH buckets, and only compare documents that share a bucket.

The Jaccard similarity of two sets is defined below, and the probability that their MinHash values match is exactly this value.

$$
J(A, B) = \frac{|A \cap B|}{|A \cup B|} = \Pr\left[\min h(A) = \min h(B)\right]
$$

## Code

```python
import hashlib

def shingles(text: str, k: int = 5) -> set[str]:
    """Build the set of character k-shingles."""
    return {text[i:i + k] for i in range(len(text) - k + 1)}

def minhash(items: set[str], num_perm: int = 128) -> list[int]:
    signature = []
    for seed in range(num_perm):
        signature.append(min(
            int(hashlib.md5(f"{seed}:{s}".encode()).hexdigest(), 16)
            for s in items
        ))
    return signature
```

Inline code looks like `num_perm=128`.

## Takeaways

- Shingle length and the number of hashes trade **accuracy for speed**.
- Set the threshold too low and distinct documents get grouped as duplicates.
- In a real pipeline, log document counts and samples before and after deduplication.
