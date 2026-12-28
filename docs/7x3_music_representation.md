# 7×3 Music Representation and AI Pipeline

This document consolidates the core concepts, mathematical foundations, visualization strategies, and algorithmic/AI integration for a unified, key-aware 7×3 grid music representation.

---

## 1. 7×3 Grid Representation (Structural Layer)

* **Rows** (`i = 0..6`): natural-note classes in order: C, D, E, F, G, A, B
* **Columns** (`j ∈ {-1, 0, +1}`): accidentals relative to the key signature

  * `j = –1`: one semitone below the note of the key
  * `j = 0`: the note as the key signature leaves it (no written accidental)
  * `j = +1`: one semitone above the note of the key
* **Octave index** (`o_idx ∈ 0..O–1`): index into the chosen octave list

A single note maps to a grid coordinate:

```
g(n) = (i, j_rel, o_idx)
  where i = diatonic row,
        j_rel = relative accidental in key (-1,0,+1),
        o_idx = index of octave layer
```

---

## 2. Acoustic Scalar Mapping (Pitch Height)

We map each note to a monotonic integer `s(n)` to capture true pitch distance:

1. **Equal divisions per octave**:

   ```
   D = 12  # (12-tone equal temperament by default)
   o0 = 0  # Base octave index (default to 0, or e.g. 4 for MIDI middle C reference)
   ```
2. **Diatonic bases** (12-EDO naturals):

   ```
   Base semitone intervals for natural notes C, D, E, F, G, A, B in 12-EDO
   DIATONIC_BASE = [0,2,4,5,7,9,11]
   ```
3. **Index within octave**:

   ```
   idx(i,j_abs) = DIATONIC_BASE[i] + j_abs
   ```

   `j_abs` is the real accidental of the note (♭ = -1, ♯ = +1), not its column. From a column, first add the key signature: `j_abs = j_rel + m_k[i]` (see section 4).
4. **Full scalar**:

   ```
   s(n) = D*(octave - o0) + idx(i,j_abs)
   ```

This produces MIDI-style pitch numbers (standard MIDI numbers with `o0 = -1`). Other tunings need their own `DIATONIC_BASE` and accidental size: scaling the 12-EDO values does not give whole steps.

---

## 3. Dual Metrics

* **Grid-metric** `d_g(g1,g2)`: Manhattan distance on the 7×3×O lattice:

  ```
  d_g = |i2 - i1| + |j2 - j1| + |o2 - o1|
  ```
* **Acoustic-metric** `d_s(n1,n2)`: true semitone distance:

  ```
  d_s = |s(n2) - s(n1)|
  ```

Use `d_g` for visualization and combinatorial tasks; use `d_s` for harmonic and AI analysis.

---

## 4. Key Signature Shifts

Each major key `k` has a **shift vector** `m_k[0..6] ∈ {-1,0,+1}` for {C,D,E,F,G,A,B}:

```text
KEY_SHIFTS = {
    "C":  [0,0,0,0,0,0,0],
    "G":  [0,0,0,1,0,0,0],
    "D":  [1,0,0,1,0,0,0],
    "A":  [1,0,0,1,1,0,0],
    "E":  [1,1,0,1,1,0,0],
    "B":  [1,1,0,1,1,1,0],
    "F#": [1,1,1,1,1,1,0],
    "C#": [1,1,1,1,1,1,1],
    "F":  [0,0,0,0,0,0,-1],
    "Bb": [0,0,-1,0,0,0,-1],
    "Eb": [0,0,-1,0,0,-1,-1],
    "Ab": [0,-1,-1,0,0,-1,-1],
    "Db": [0,-1,-1,0,-1,-1,-1],
    "Gb": [-1,-1,-1,0,-1,-1,-1],
    "Cb": [-1,-1,-1,-1,-1,-1,-1]
}
```

For **minor keys**, use the shift vector of the relative major key (e.g., A Minor uses C Major shifts).

The **relative column** becomes:

```
j_rel = j_abs – m_k[i]
```

Notes of the key (`j_abs = m_k[i]`) land in the center column, and natural notes (`j_abs = 0`) at column `-m_k[i]`, maintaining a uniform 7×3×O lattice across keys.

---

## 5. Visual Examples

**C Major** (all defaults in center column)

```
C♭ | **C** | C♯
D♭ | **D** | D♯
... etc.
```

**G Major** (F shifts right):

```
F♮ | **F♯** | F𝄪
```

Read columns as (a semitone below | in the key | a semitone above).

---

## 6. Metric Comparison

Examples in C major:

| Interval    | Example    | Grid-metric `d_g` | Acoustic-metric `d_s` |
| ----------- | ---------- | ----------------- | --------------------- |
| Minor 2nd   | E4 → F4    | 1                 | 1                     |
| Minor 2nd   | C4 → D♭4   | 2                 | 1                     |
| Minor 2nd   | B4 → C5    | 7                 | 1                     |
| Major 2nd   | C4 → D4    | 1                 | 2                     |
| Perfect 5th | C4 → G4    | 4                 | 7                     |
| Octave leap | C4 → C5    | 1                 | 12                    |

The same interval can have different grid distances: it depends on the column, and on whether the octave changes between B and C.

Visual adjacency ≠ true pitch proximity, motivating dual metrics.

---

## 7. Algorithmic & AI Integration

### Data Pipeline

1. Parse MIDI/MusicXML → quantized time frames
2. Convert active notes → 7×3×O binary grid
3. (Optional) Append `s(n)` scalar arrays and key one-hot
4. Flatten to `(T, F)` feature sequences

### Model Architectures

* RNNs / Transformers for sequence modeling
* CNNs on grid-frames (2D/3D) for pattern detection
* VAEs / Diffusion for generative tasks

### Example (PyTorch)

```python
# Input: X shape (T, B, F)
# TransformerEncoder(..., batch_first=True)
```

---

## 8. Implementation Roadmap

1. **Dataset**: e.g. Bach Chorales, MAESTRO
2. **Preprocessing**: `src/preprocess.py` with `pretty_midi`
3. **Positional Encodings**: add to `d_model`
4. **Model**: `src/models.py` Transformer
5. **Train / Eval**: `src/train.py`, `src/evaluate.py` with `BCEWithLogitsLoss`
6. **Tests**: `tests/test_preprocess.py` etc.
7. **Demo**: Streamlit / Gradio in `demos/`

---

## 9. Platforms & Deployment

* **Code & Env**: Python, Jupyter, VS Code
* **Libraries**: `pretty_midi`, `torch`, `transformers`
* **Visualization**: Matplotlib, Plotly, VexFlow
* **Deployment**: Hugging Face Hub, Replicate, Streamlit/Gradio

---
