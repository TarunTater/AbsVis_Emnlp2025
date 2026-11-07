# AbsVis — Benchmarking How Humans and Vision-Language Models “See” Abstract Concepts in Images - EMNLP 2025 Long Paper (Main)

[![Paper](https://img.shields.io/badge/EMNLP%202025-Paper-red)](https://aclanthology.org/2025.emnlp-main.417/)
[![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/Tarun/AbsVis)
[![License](https://img.shields.io/badge/Annotations-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

<p align="center">
  <img src="assets/teaser.jpg" alt="AbsVis overview: three images (anticipation, finale, elephant) with the concepts humans, Qwen2-VL and LLaVA attributed to each, shared concepts highlighted, and an example human explanation" width="100%">
</p>

AbsVis is the dataset accompanying the EMNLP 2025 paper  
**"AbsVis — Benchmarking How Humans and Vision-Language Models 'See' Abstract Concepts in Images."**  
It examines how abstract concepts (e.g., *catastrophe, geography, strategy, mercy*) are visually represented in real images and how humans and vision–language models attribute concepts to those images.


🔗 **ACL Anthology:**  
https://aclanthology.org/2025.emnlp-main.417/

🤗 **Hugging Face (with images):**  
https://huggingface.co/datasets/Tarun/AbsVis

The Hugging Face version includes all 675 original images, each with its Creative Commons license and photographer attribution:

```python
from datasets import load_dataset

images = load_dataset("Tarun/AbsVis", "images", split="train")            # 675 images + noun + license/attribution
annotations = load_dataset("Tarun/AbsVis", "annotations", split="train")  # human, Qwen and LLaVA concept–explanation pairs
```

---

## At a Glance

- **675 images** from YFCC100M, 3 per noun, for **225 nouns** spanning the concreteness scale (75 abstract, 75 mid-range, 75 concrete)
- **~14K concept–explanation pairs**: up to 15 per image from humans (240 Prolific participants), plus 3 per image each from **Qwen2-VL-7B-Instruct** and **LLaVA-NeXT** (`llava-v1.6-mistral-7b-hf`)
- Every concept comes with a free-text **explanation** of *why* the image evokes it

**Main findings:** humans attribute more varied concepts than VLMs. Concepts attributed by *both* humans and VLMs are the most preferred, and explanations strengthen the perceived attributions.

## Examples

<table>
<tr>
<th width="33%"><i>forgiveness</i> (abstract)</th>
<th width="33%"><i>catastrophe</i> (mid-range)</th>
<th width="33%"><i>penguin</i> (concrete)</th>
</tr>
<tr>
<td><img src="assets/examples/forgiveness.jpg" alt="Woman looking out a window with a quote about forgiveness"></td>
<td><img src="assets/examples/catastrophe.jpg" alt="Car destroyed by a tornado among broken trees"></td>
<td><img src="assets/examples/penguin.jpg" alt="Penguin swimming alone in calm water"></td>
</tr>
<tr>
<td>
<b>Humans</b> (15): embrace, emotional burden, forgiveness, freedom, open-minded, peaceful, reflection, sadness, tension, wisdom, …<br>
<i>freedom</i>: "the message implies that forgiveness offers emotional freedom"<br><br>
<b>Qwen</b>: forgiveness, mental space, isabelle holland<br>
<b>LLaVA</b>: inspiration, motivation, reflection
</td>
<td>
<b>Humans</b> (15): accident, anxiety, curiosity, damage, fear, pain, recovery, ruin, sadness, warning, …<br>
<i>anxiety</i>: "seeing crashes like this make me apprehensive to get into a car and drive myself"<br><br>
<b>Qwen</b>: accident, damage, nature<br>
<b>LLaVA</b>: abandonment, desolation, destruction
</td>
<td>
<b>Humans</b> (15): beauty of nature, calm, cold, learning, nature, peace, song, summer, waterproof, wildlife, …<br>
<i>peace</i>: "nature is peace for the soul"<br><br>
<b>Qwen</b>: reflection, solitude, tranquility<br>
<b>LLaVA</b>: nature, serenity, solitude
</td>
</tr>
</table>

<sub>Images (unmodified, from YFCC100M/Flickr):
<a href="http://www.flickr.com/photos/85608594@N00/10321368135/">"As long as you don't forgive…"</a> by symphony of love, <a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a> ·
<a href="http://www.flickr.com/photos/40567541@N08/8815632720/">"Car destroyed by tornado in Granbury, TX"</a> by State Farm, <a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a> ·
<a href="http://www.flickr.com/photos/91351004@N00/424856940/">"Swimming Penguin"</a> by Nrbelex, <a href="https://creativecommons.org/licenses/by-sa/2.0/">CC BY-SA 2.0</a></sub>

---

## Repository Structure

This repository currently includes:

### `metadata/nouns_list.csv`
This file contains the set of nouns used in the AbsVis dataset.  
Each noun is matched with its concreteness rating and assigned one of three categories based on the rating:

- **abstract**  
- **mid-range**  
- **concrete**

---

### `metadata/image_noun_mapping.csv`
This file lists every **image–noun pair** used in the AbsVis dataset.  
Each row contains a single image name and the noun associated with that image.

**Columns:**
- `image_name`  
- `noun`



---

### `metadata/noun_image_mapping.csv`
This file lists every **noun–image pair**, in the reverse direction of the previous file.  
Each row contains a noun and one of its associated image names.

**Columns:**
- `noun`  
- `image_name`

---

### `metadata/images_list.csv`
This file contains the complete set of **unique image names** used in the AbsVis dataset.  
Each row contains a single image ID.

**Columns:**
- `image_name`

---

### `annotations/` (human & model explanations)

Concept-explanation pairs from humans and two vision-language models (Qwen2-VL-7B-Instruct, LLaVA-NeXT).
Every row is one pair: a concept the annotator attributed to an image, plus their explanation of why the image conveys it.

| file | rows | content |
|---|---|---|
| `annotations/annotations_human_raw.csv` | 10,121 | human pairs (5 participants x 3 pairs per image) |
| `annotations/annotations_human_annotators.csv` | 10,121 | the same human pairs, same row order, plus who wrote each pair |
| `annotations/annotations_llava_raw.csv` | 2,025 | LLaVA pairs (3 per image) |
| `annotations/annotations_qwen_raw.csv` | 2,025 | Qwen pairs (3 per image) |
| `annotations/annotations_all_raw.csv` | 14,171 | all of the above in one file, with a `source` column |

**Columns**

| column | files | meaning |
|---|---|---|
| `image_name` | all | image ID (YFCC100M hash); joins with `metadata/image_noun_mapping.csv` to get the target noun |
| `source` | `annotations_all_raw.csv` | who produced the pair: `human`, `llava` or `qwen` |
| `concept` | all | the attributed concept (lowercased) |
| `explanation` | all | free-text explanation of how the image conveys the concept |
| `annotator_id` | `annotations_human_annotators.csv` | anonymized participant ID (`P001`-`P240`). Each participant completed exactly one annotation form, so the same ID marks the same person across all images they annotated. IDs are randomly assigned and cannot be linked back to participants. |
| `form_id` | `annotations_human_annotators.csv` | annotation form (`F01`-`F48`). A form is a set of up to 18 images; every image in a form was annotated by the same 5 participants. |
| `pair_order` | `annotations_human_annotators.csv` | position (1, 2 or 3) of the pair among the three pairs that participant wrote for that image |

**Example** (`annotations_human_annotators.csv`, image `0ab2de6e9d9a397b4c853f26672d11`, target noun *chess*):

| image_name | concept | explanation | annotator_id | form_id | pair_order |
|---|---|---|---|---|---|
| 0ab2de6e9d9a397b4c853f26672d11 | game | the images display is a chess game | P003 | F26 | 1 |
| 0ab2de6e9d9a397b4c853f26672d11 | king and queen | it shows that the players already have kings and queens ... | P003 | F26 | 2 |
| 0ab2de6e9d9a397b4c853f26672d11 | domination | it shows that the white chess player is dominating the game. | P003 | F26 | 3 |
| 0ab2de6e9d9a397b4c853f26672d11 | complexity | the image conveys a chess problem that is complex in nature ... | P025 | F26 | 1 |

Rows with the same `annotator_id` and `image_name` are the three pairs one participant wrote for that image;
the image has 15 such rows from 5 participants (all in form `F26`).

**Note on human explanation counts:**  
Each image was annotated by five participants with three concept–explanation pairs each (15 per image). One participant provided only two pairs for four images, so the human CSV contains 10,121 pairs.

**Note on model outputs:** for 15 images (LLaVA) and 1 image (Qwen), the model returned concept names without explanations; these rows have an empty `explanation`.

**Correction (2026-11):** An earlier version of the CSVs
- omitted 43 valid human concept-explanation pairs due to a bug in concept-spelling normalization,
- mis-parsed two human pairs and truncated three human explanations that contained a colon,
- contained garbled characters (encoding errors) in 49 human fields,
- stored the model concepts of the 16 images above as `concept1`/`concept2`/`concept3` with the concept in the explanation column,
- had a stray trailing comma at the end of many model explanations.

---



## Related work

- Tarun Tater, Sabine Schulte im Walde, and Diego Frassinelli. 2024. [Unveiling the Mystery of Visual Attributes of Concrete and Abstract Concepts: Variability, Nearest Neighbors, and Challenging Categories](https://aclanthology.org/2024.emnlp-main.1203/). In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing*, pages 21581-21597, Miami, Florida, USA. Association for Computational Linguistics.
- Tarun Tater, Sabine Schulte im Walde, and Diego Frassinelli. 2024. [Evaluating Semantic Relations in Predicting Textual Labels for Images of Abstract and Concrete Concepts](https://aclanthology.org/2024.cmcl-1.18/). In *Proceedings of the Workshop on Cognitive Modeling and Computational Linguistics*, pages 214-220, Bangkok, Thailand. Association for Computational Linguistics.

---

## 📚 Citation

If you use **AbsVis**, please cite:

```bibtex
@inproceedings{tater-etal-2025-absvis,
    title = "{A}bs{V}is {--} Benchmarking How Humans and Vision-Language Models ``See'' Abstract Concepts in Images",
    author = "Tater, Tarun  and
      Frassinelli, Diego  and
      Schulte im Walde, Sabine",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.emnlp-main.417/",
    doi = "10.18653/v1/2025.emnlp-main.417",
    pages = "8260--8281",
    ISBN = "979-8-89176-332-6",
}
```
