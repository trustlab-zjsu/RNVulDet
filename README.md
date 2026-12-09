# RNVulDet

This repo is a python implementation of our *RNVulDet* – a tool that incorporates taint analysis techniques to automatically unearth random number vulnerabilities and detect attack transactions.


## Overview
<div align=center><img width="880" height="280" src="./figs/overview.png"/></div>
*RNVulDet* comprises preprocessing and simulated execution. This Figure depicts the overall architecture of our proposed *RNVulDet*. In particular, RNVulDet engages in four main components to perform taint analysis, i.e., stack state examination, memory segmentation, storage key-value pair comparison, and transaction replay.

## Usage
```
python3.10 main.py BYTECODE_FILE [-o OUTPUT_FILE]
```

## Dataset
Dataset\_1 contains 34 smart contracts reported to possess the random number bug.

Dataset\_2 includes a total of 214 smart contracts that do not have random number vulnerabilities.

Dataset\_3 consists of 4,617 potential victim contracts, 43,051 potential malicious contracts, and 49,951 suspicious transactions for experiments.

## Citation

If you use this work, please cite the [paper](https://doi.org/10.1109/TSE.2023.3271417).

```bibtex
@article{qian2023demystifying,
  title = {Demystifying Random Number in {Ethereum} Smart Contract: Taxonomy, Vulnerability Identification, and Attack Detection},
  author = {Qian, Peng and He, Jianting and Lu, Lingling and Wu, Siwei and Lu, Zhipeng and Wu, Lei and Zhou, Yajin and He, Qinming},
  journal = {IEEE Transactions on Software Engineering},
  year = {2023},
  volume = {49},
  number = {7},
  pages = {3793--3810},
  doi = {10.1109/TSE.2023.3271417}
}
```
