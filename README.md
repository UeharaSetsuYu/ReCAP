<h1 align="center">ReCAP</h1>
<p align="center">
  <strong>Cross-View Prototype Calibration via Reciprocal Cyclic Transitions for Incomplete and Noisy Multi-View Clustering</strong>
</p>
<p align="center">
  <b>ICLR 2027</b> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2612.32852">📄 Paper</a> &nbsp;·&nbsp;
 <!-- <a href="https://openreview.net/forum?id=Vya5rcQHsQ">💬 OpenReview</a> &nbsp;·&nbsp;-->
  💻 Code &nbsp;·&nbsp;
  <a href="https://github.com/UeharaSetsuYu/Multi-view-Datasets">🗂️ Datasets</a>
</p>
<p align="center">
  If ReCAP helps your research, please consider giving this repository a star ⭐ and citing the paper!
</p>

## <img src="icon/icon_new_1.png" width="28" alt="" align="absmiddle"> News

- 🎉 Our paper on **ReCAP** has been accepted at **ICLR 2027**!
- 📝 We are preparing the camera-ready version and will share it here once it is finalized.

## <img src="icon/icon_new_2.png" width="28" alt="" align="absmiddle"> Introduction

### <img src="icon/icon_new_3.png" width="23" alt="" align="absmiddle"> Motivation

A bird image and its text description can each reveal the species, but either view may be missing or noisy. When these gaps change which samples appear similar, the cluster centers learned in each view can drift. Several image prototypes may then match the same text prototype. How can we tell whether a match works in both directions?

### <img src="icon/icon_new_4.png" width="23" alt="" align="absmiddle"> Method

**ReCAP** (**Re**ciprocal **C**yclic c**A**libration of cross-view **P**rototypes) learns a shared clustering from the available observations without filling in missing views. It tests a match by asking how likely a round trip through the other view is to return to the starting prototype.
 <b>Prototype in A</b> → Samples in B → <b>Prototype in B</b> → Samples in A → <b>Prototype in A</b>

1. **View-Specific Reconstruction (VRM)** trains a separate autoencoder for each view using its observed samples.
2. **Prototype Aggregation (PAM)** uses contrastive learning on a mutual nearest-neighbor graph to preserve local neighborhoods and stabilize cluster prototypes.
3. **Prototype Cyclic Calibration (PCC)** rewards returns to the starting prototype in both directions. A visitation regularizer discourages the model from routing most of the returning probability to just a few prototypes.

### <img src="icon/icon_new_5.png" width="23" alt="" align="absmiddle"> Results

Across six benchmark datasets, ReCAP achieves strong clustering performance when views are missing, features are noisy, or both conditions occur together.

### <img src="icon/icon_new_6.png" width="23" alt="" align="absmiddle"> Dataset

We evaluate ReCAP on six widely used multi-view benchmark datasets (DHA, Hdigit, CUB, Caltech5V, NUS-WIDE, Reuters). For dataset descriptions and download links, please refer to our [Multi-view-Datasets](https://github.com/UeharaSetsuYu/Multi-view-Datasets) repository.

If you find this dataset collection helpful, a ⭐ would be greatly appreciated!


## <img src="icon/icon_new_7.png" width="28" alt="" align="absmiddle"> Training

🚧 We are organizing the code and will release it with training instructions after the paper is published.

## <picture><source type="image/png" srcset="data:image/png;base64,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"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f64c.png" width="28" height="28" alt="🙌" align="absmiddle"></picture> Citation

If you use ReCAP in your research, please cite our paper.

```bibtex
@inproceedings{lin2027recap,
  title={Cross-View Prototype Calibration via Reciprocal Cyclic Transitions for Incomplete and Noisy Multi-View Clustering},
  author={Lin, Yuchen and Xu, Kunpeng and Chen, Lifei},
  booktitle={The Fifteenth International Conference on Learning Representations},
  year={2027}
}
```
