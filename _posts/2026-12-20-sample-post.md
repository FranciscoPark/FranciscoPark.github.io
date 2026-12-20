---
# 샘플 글입니다. 레이아웃 확인용이며, 이 파일과 _posts_en/의 같은 이름 파일,
# assets/blog/2026-12-20-sample-post/ 폴더를 지우면 깨끗이 사라집니다.
title: "[샘플] MinHash로 중복 문서 걸러내기"
summary: 레이아웃 확인용 샘플 글입니다. 제목, 코드, 그림, 목록, 수식이 어떻게 보이는지 확인할 수 있습니다.
tags: [Data, Python]
sample: true
math: true
---

> 이 글은 블로그 레이아웃을 확인하기 위한 **샘플**입니다. 실제 글을 올리기 전에 지워 주세요.

대규모 웹 데이터로 언어 모델을 학습할 때, 거의 같은 문서가 여러 번 들어가면 모델은 그 내용을 지나치게 외우게 됩니다. 이 글에서는 MinHash와 LSH로 비슷한 문서를 빠르게 찾아내는 기본 흐름을 정리합니다.

## 전체 흐름

![문서를 shingle로 나누고 MinHash 서명을 만든 뒤 LSH로 후보 쌍을 찾는 흐름](/assets/blog/2026-12-20-sample-post/pipeline.svg)
*그림 1. 문서에서 후보 중복 쌍까지의 흐름*

1. 문서를 길이 $$k$$의 shingle 집합으로 바꿉니다.
2. 여러 해시 함수로 MinHash 서명을 만듭니다.
3. 서명을 band로 나누어 LSH 버킷에 넣고, 같은 버킷의 문서끼리만 비교합니다.

두 집합의 Jaccard 유사도는 다음과 같이 정의되며, MinHash 값이 같을 확률이 바로 이 값과 같습니다.

$$
J(A, B) = \frac{|A \cap B|}{|A \cup B|} = \Pr\left[\min h(A) = \min h(B)\right]
$$

## 코드

```python
import hashlib

def shingles(text: str, k: int = 5) -> set[str]:
    """문자 단위 k-shingle 집합을 만듭니다."""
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

인라인 코드는 `num_perm=128`처럼 보입니다.

## 정리

- shingle 길이와 해시 개수는 **정확도와 속도**를 맞바꾸는 값입니다.
- 임계값을 너무 낮추면 서로 다른 문서까지 중복으로 묶입니다.
- 실제 파이프라인에서는 중복 제거 전후의 문서 수와 샘플을 함께 기록해 두는 편이 좋습니다.
