# The course cut-paper style

![Reference illustration of a teapot](reference.png)

Use the teapot to judge the style. Look for bold, flat silhouettes with slightly irregular edges, a navy/rust/ochre palette and warm cream paper. A picture can match those choices and still show the wrong object.

| File | How it is used |
|---|---|
| `train/*.png` and `train/metadata.jsonl` | Twelve original 512 × 512 illustrations, one object per image. The captions pair the object with the phrase “in the course cut-paper style”. |
| `reference.png` | The visual reference for reviewers. Keep it out of training. |
| `heldout.json` | Four unseen briefs and fixed random seeds. Generate each twice, once with the base model and once with the adapter. |
| [Recorded comparison](example-run/) | Eight real outputs and their timings. Use these to inspect an adapter that completed training without changing any of the four pictures. |

The drawings were made for this course from simple shapes and curves. The training images, the reference teapot and the four evaluation subjects are distinct. The reference is an example of the requested look. Each evaluation brief specifies its own object and details.
