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

## <img src="icon/icon_new_8.png" width="28" alt="" align="absmiddle"> Citation

If you use ReCAP in your research, please cite our paper.

```bibtex
@inproceedings{lin2027recap,
  title={Cross-View Prototype Calibration via Reciprocal Cyclic Transitions for Incomplete and Noisy Multi-View Clustering},
  author={Lin, Yuchen and Xu, Kunpeng and Chen, Lifei},
  booktitle={The Fifteenth International Conference on Learning Representations},
  year={2027}
}
```
