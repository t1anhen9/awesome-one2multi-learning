# Contributing

Thank you for helping maintain this collection.

## Scope

This collection accepts only papers that explicitly introduce, evaluate, or extend the one2multi learning setting, along with their supporting benchmarks, datasets, and implementations.

General background papers are outside the scope. Sharing an individual component, such as a self-supervised encoder or a localization method, is not sufficient for inclusion.

## Required Information

For each proposed entry, include:

1. Exact paper title and author names.
2. Publication year and verified venue, or `arXiv preprint` when no accepted publication is documented.
3. A stable link to the paper, preferably an arXiv abstract page, DOI, or publisher page.
4. One sentence explaining its contribution to one2multi learning and any extensions to the original setting.
5. Optional official code and dataset links.

Keep one entry per paper and include its code and dataset links in that entry. Do not label a paper with a conference name solely because it has been submitted there. If a preprint later appears in a conference or journal, update the existing entry instead of adding a duplicate.

## Suggested Entry Format

```markdown
### Exact Paper Title

Authors

*Venue or arXiv preprint, Year*

[Paper](URL) · [Code](URL) · [Dataset](URL)

A concise description of the paper's contribution to one2multi learning.
```

Omit unavailable links rather than adding placeholders. For an evaluation-setting comparison, specify the learning-image composition, annotation types, use of pretrained models, and target tasks when these are material to the claim.

## Example: One2multi Learning

The founding paper has a public arXiv page at https://arxiv.org/abs/2611.35696. Use the abstract page for the Paper link rather than the direct PDF URL, so readers can access its metadata and version history.

```markdown
### One2multi Learning

Heng Tian, Dequan Gong, Tingyi Chen, Shaobo Ma, Su Liu, Fubo Zhang

*arXiv preprint, 2026*

[![arXiv](https://img.shields.io/badge/arXiv-2611.35696-b31b1b.svg)](https://arxiv.org/abs/2611.35696)
[![Code](https://img.shields.io/badge/Code-GitHub-181717?logo=github)](https://github.com/t1anhen9/one2multi-learning)
[![Dataset](https://img.shields.io/badge/Dataset-Hugging%20Face-FFD21E?logo=huggingface)](https://huggingface.co/datasets/hengtian/one2multi-training)

Introduces one2multi learning, a benchmark, and a unified baseline for learning from a few category-labeled single-object images to perform multiple visual tasks in multi-object scenes.
```

Badges are optional, but each must link to the corresponding paper, official implementation, or dataset. Do not add a separate entry for a new arXiv version. Update the original entry when bibliographic information or resource links change, and do not disclose confidential submission or review status.

## Submission Checklist

- Verify information against the paper or its official project page.
- Check that the paper is not already listed.
- Use neutral descriptions without unsupported performance claims.
- Add each paper as a single entry under Papers.
- Use English throughout the repository.
- Do not upload copyrighted paper PDFs, private review materials, access tokens, or datasets.

Open an issue to suggest a resource, or submit a pull request with the README changes. Corrections to metadata, categorization, and broken links are welcome.
