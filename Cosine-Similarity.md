# Cosine Similarity — Preview‑Safe Guide

## What it measures
**Cosine similarity** measures how similar two vectors are by the angle between them.  
- Range: **[-1, 1]** (often **[0, 1]** if values are non‑negative).  
- **1** = same direction 
- **0** = orthogonal
- **-1** = opposite.

---

## Formula (plain text)
```
cos_sim(a, b) = (Σ_i a_i * b_i) / ( sqrt(Σ_i a_i^2) * sqrt(Σ_i b_i^2) )
```

- Numerator = dot product.  
- Denominator = product of vector magnitudes (Euclidean norms).

Cosine distance (sometimes used):  
```
cos_dist(a, b) = 1 - cos_sim(a, b)
```

---

## Worked example
Let a = [1, 2, 3], b = [4, 0, 8]

1) Dot product  
```
1*4 + 2*0 + 3*8 = 4 + 0 + 24 = 28
```

2) Norms  
```
||a|| = sqrt(1^2 + 2^2 + 3^2) = sqrt(14) ≈ 3.741657
||b|| = sqrt(4^2 + 0^2 + 8^2) = sqrt(80) ≈ 8.944272
```

3) Cosine similarity  
```
cos_sim = 28 / (3.741657 * 8.944272) ≈ 0.836660
```

---

## When to Use (and Not Use)

**Use when:**
- You care about **topic/content similarity** more than absolute size (e.g., text/document embeddings).
- Input features are **non‑negative counts** or **L2‑normalized embeddings**.

**Beware when:**
- Zero or near‑zero vectors occur (define a policy).
- You actually need **magnitude** information (then consider Euclidean distance or cosine *distance* \(1-\text{cosine\_sim}\)).
- Features mix incomparable scales (normalize first).

---

