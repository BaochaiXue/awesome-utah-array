# Awesome Utah Array: Foundation Models and Machine Learning for Intracortical Recordings

![](https://img.shields.io/badge/PaperNumber-40-brightgreen)
![](https://img.shields.io/badge/HighlightedPaperNumber-5-brightgreen)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **foundation models**, **machine learning models**, **benchmarks**, **datasets and tools**, and
**reviews** for neural data recorded with ***Utah arrays*** (Blackrock microelectrode arrays): intracortical spiking
activity from people using brain-computer interfaces, such as the BrainGate participants behind the Brain-to-Text
benchmarks, and from non-human primates performing motor tasks. Every paper listed here uses or reviews Utah-array
recordings. This repository compiles
- pretrained and foundation models of intracortical population activity, including end-to-end speech (brain-to-text)
  decoders (_with available code where released_)
- machine learning and statistical models of Utah-array recordings: latent dynamics, alignment across sessions and
  subjects, and decoding
- benchmarks, datasets, Python libraries and data platforms for intracortical neural and behavioral data
- perspectives and reviews on intracortical population dynamics and brain-computer interfaces

though it may not be fully exhaustive. This list is adapted from
[Awesome Foundation Models for the Brain](https://github.com/deyingsong/awesome-brain-fm), keeping the work that
involves Utah-array recordings; it is a work in progress and will be updated regularly.

![Utah-array recordings, population activity, neural foundation models, and decoding of speech, movement and latent dynamics](fig/banner.png)

> If you have any suggestions or want to contribute, feel free to reach out or open an issue!

## Table of Contents
- [Awesome Utah Array](#awesome-utah-array-foundation-models-and-machine-learning-for-intracortical-recordings)
  - [Table of Contents](#table-of-contents)
  - [Keywords Convention](#keywords-convention)
  - [Papers with pretrained models](#papers-with-pretrained-models-total-9)
  - [Datasets and Tools](#datasets-and-tools)
  - [Other related papers](#other-related-papers-total-31-highlighted-total-5)
    - [Machine learning and statistical models](#machine-learning-and-statistical-models-total-29-highlighted-total-5)
    - [Perspective and review](#perspective-and-review-total-2)
  - [Benchmarks](#benchmarks)
  - [Other Resources](#other-resources)
  - [Open Challenges](#open-challenges)
  - [Acknowledgements](#acknowledgements)


### Keywords Convention

subject:
![](https://img.shields.io/badge/Human-blue) Data from human.
![](https://img.shields.io/badge/NHP-blue) Data from non-human primates.
![](https://img.shields.io/badge/Rat-blue) Data from rat.
![](https://img.shields.io/badge/Mouse-blue) Data from mouse.


recording method:
![](https://img.shields.io/badge/Ephys-green) Electrophysiology recording.
![](https://img.shields.io/badge/Calcium-green) Calcium imaging.
![](https://img.shields.io/badge/fMRI-green) fMRI imaging.

Task:
![](https://img.shields.io/badge/Visual-orange) Visual task or passively looking.
![](https://img.shields.io/badge/Language-orange) Speech processing.
![](https://img.shields.io/badge/Motor-orange) Motor task, such as reaching.
![](https://img.shields.io/badge/Decision-orange) Decision making task, such as 2AFC or context-dependent 2AFC.
![](https://img.shields.io/badge/WM-orange) Working memory task, such as timing interval reproduction task.
![](https://img.shields.io/badge/Navigation-orange) Spatial navigation task.

<!-- Highlights:
![](https://img.shields.io/badge/Mutli_area-FF0000) Data from at least 3 brain areas, or from both cortical and subcortical areas. -->


## Papers with pretrained models (Total: 9)
- MAS-BIT: A Multi-Agent System for End-to-End BraIn-to-Text Decoding [[arXiv 2026](https://arxiv.org/abs/2611.29457)] [[GitHub](https://github.com/BaochaiXue/Multi_Agent_System_for_BraIn_to_Text)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Language-orange)
- FETTUCCINE: Fast and efficient brain-to-text decoding on mobile devices [[NeurIPS 2026](https://arxiv.org/abs/2611.18561)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Language-orange)
- MOST-OPSD: Dual-Level Speech-Prior Distillation for High-Performance Language BCIs [[ICLR 2027 submission](https://openreview.net/forum?id=8OuDiCC4lw)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Language-orange)
- BIT: A cross-species neural foundation model for end-to-end speech decoding [[arXiv 2025](https://arxiv.org/abs/2511.21740)] [[GitHub](https://github.com/yzhang511/bit)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Language-orange)
- NDT3: A Generalist Intracortical Motor Decoder [[bioRxiv 2025](https://www.biorxiv.org/content/10.1101/2025.02.02.634313v1.abstract)] [[GitHub](https://github.com/joel99/ndt3)] [[model weights](https://huggingface.co/joel99/ndt3)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Multi-X DDM: One Model to Train Them All: A Unified Diffusion Framework for Multi-Context Neural Population Forecasting [[arXiv 2024](https://openreview.net/forum?id=R9feGbYRG7)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green)
- Neural Data Transformer 2: Multi-context Pretraining for Neural Spiking Activity [[NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/fe51de4e7baf52e743b679e3bdba7905-Abstract-Conference.html)] [[GitHub](https://github.com/joel99/context_general_bci)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- POYO-1: A Unified, Scalable Framework for Neural Population Decoding [[NeurIPS 2023](https://arxiv.org/abs/2310.16046)] [[GitHub](https://github.com/neuro-galaxy/poyo)] [[data](https://brainsets.readthedocs.io/en/latest/glossary/brainsets.html#perich-miller-population-2018)] [[website](https://poyo-brain.github.io)] [[model weights](https://torch-brain.s3.amazonaws.com/model-zoo/poyo_mp.ckpt)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- CEBRA: Learnable latent embeddings for joint behavioural and neural analysis [[Nature 2023](https://www.nature.com/articles/s41586-023-06031-6)] [[GitHub](https://github.com/AdaptiveMotorControlLab/cebra)] [[website](https://cebra.ai)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Mouse-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Calcium-green) ![](https://img.shields.io/badge/Motor-orange) ![](https://img.shields.io/badge/Visual-orange)


## Datasets and Tools

- DANDI Archive: an archive for publishing and sharing neurophysiology data including electrophysiology, optophysiology, and behavioral time-series, and images from immunostaining experiments. [[website](https://dandiarchive.org)]
- <mark>temporaldata: a Python package that provides advanced data structures and methods to work with multi-modal, multi-resolution time series data</mark> [[GitHub](https://github.com/neuro-galaxy/temporaldata)] [[installation](https://temporaldata.readthedocs.io/en/latest/concepts/installation.html)] [[tutorial](https://temporaldata.readthedocs.io/en/latest/concepts/creating_objects.html)] [[documentation](https://temporaldata.readthedocs.io/en/latest/package.html)]
- <mark>brainsets: a Python package for processing neural data into a standardized format</mark> [[GitHub](https://github.com/neuro-galaxy/brainsets)] [[installation](https://brainsets.readthedocs.io/en/latest/concepts/installation.html)] [[tutorial](https://brainsets.readthedocs.io/en/latest/concepts/using_existing_data.html)] [[documentation](https://brainsets.readthedocs.io/en/latest/package/core.html#)]
- NeMoS: a statistical modeling framework optimized for systems neuroscience in Python, currently focusing on the Generalized Linear Model (GLM). [[GitHub](https://github.com/flatironinstitute/nemos)] [[installation](https://nemos.readthedocs.io/en/latest/installation.html)] [[tutorial](https://nemos.readthedocs.io/en/latest/tutorials/README.html)] [[documentation](https://nemos.readthedocs.io/en/latest/api_reference.html)]
- pynapple: a light-weight Python library for neurophysiological data analysis [[GitHub](https://github.com/pynapple-org/pynapple)] [[installation](https://pynapple.org/installing.html)] [[tutorial](https://pynapple.org/user_guide/01_introduction_to_pynapple.html)] [[documentation](https://pynapple.org/index.html)]
- <mark>torch_brain: a Python library for various deep learning models designed for neuroscience</mark> [[GitHub](https://github.com/neuro-galaxy/torch_brain)] [[installation](https://torch-brain.readthedocs.io/en/latest/concepts/installation.html)] [[documentation](https://torch-brain.readthedocs.io/en/latest/package/data/index.html)]
- neurosift: a browser-based tool designed for the visualization of neuroscience data with a focus on NWB (Neurodata Without Borders) files, and enables interactive exploration of the DANDI Archive and OpenNeuro online repositories [[GitHub](https://github.com/flatironinstitute/neurosift?tab=readme-ov-file)] [[example](https://nbfiddle.app/?url=https://gist.github.com/magland/dcddee65b7549fbf0b5e142c07ffbed0%23file-neurosift-examples-ipynb)]
- lfads-torch: A modular and extensible implementation of latent factor analysis via dynamical systems [[GitHub](https://github.com/arsedler9/lfads-torch)]
- <mark>DeepLabCut: a software package for animal pose estimation</mark> [[GitHub](https://github.com/DeepLabCut/DeepLabCut)] [[installation](https://deeplabcut.github.io/DeepLabCut/docs/installation.html)] [[tutorial](https://deeplabcut.github.io/DeepLabCut/docs/beginner-guides/Training-Evaluation.html)] [[documentation](https://deeplabcut.github.io/DeepLabCut/docs/standardDeepLabCut_UserGuide.html)]
- SLEAP: Social LEAP Estimates Animal Poses [[website](https://sleap.ai)] [[installation](https://sleap.ai/installation.html)] [[tutorial](https://sleap.ai/tutorials/tutorial.html)] [[example](https://sleap.ai/notebooks/index.html)] [[documentation](https://sleap.ai/api.html)]
- B-SOiD: An Open Source Unsupervised Algorithm for Discovery of Spontaneous Behaviors [[GitHub](https://github.com/YttriLab/B-SOID)] 
- Keypoint-MoSeq: parsing behavior by linking point tracking to pose dynamics [[website](https://dattalab.github.io/moseq2-website/index.html)] [[installation](https://keypoint-moseq.readthedocs.io/en/latest/install.html)] [[tutorial](https://dattalab.github.io/moseq2-website/index.html#tutorials)] [[documentation](https://keypoint-moseq.readthedocs.io/en/latest/)]
- OpenPose: real-time multi-person system to jointly detect human body, hand, facial, and foot keypoints on single images [[GitHub](https://github.com/CMU-Perceptual-Computing-Lab/openpose)] [[installation](https://github.com/CMU-Perceptual-Computing-Lab/openpose?tab=readme-ov-file#installation)] [[tutorial](https://github.com/CMU-Perceptual-Computing-Lab/openpose/tree/master/examples/tutorial_api_python)] [[documentation](https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/doc/03_python_api.md)]
- fastplotlib: an expressive plotting library in Python that enables rapid prototyping for large scale exploratory scientific visualization [[GitHub](https://github.com/fastplotlib/fastplotlib)] [[installation](https://fastplotlib.org/ver/dev/user_guide/guide.html)] [[tutorial](https://github.com/fastplotlib/fastplotlib/blob/main/examples/notebooks/quickstart.ipynb)] [[documentation](https://www.fastplotlib.org/ver/dev/)]


## Other related papers (Total: 31, Highlighted total: 5)

### Machine learning and statistical models (Total: 29, Highlighted total: 5)


- A mosaic of whole-body representations on the human precentral gyrus [[Nature 2026](https://www.nature.com/articles/s41586-026-10653-x)] [[bioRxiv 2024](https://www.biorxiv.org/content/10.1101/2024.09.14.613041v1.abstract)] [[GitHub](https://github.com/cffan/neural_seq_decoder)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- <mark>Meta-Dynamical State Space Models for Integrative Neural Data Analysis</mark> [[ICLR 2025 spotlight](https://openreview.net/forum?id=SRpq5OBpED)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- LDNS: Latent Diffusion for Neural Spiking Data [[NeurIPS 2024 spotlight](https://arxiv.org/abs/2407.08751)] [[GitHub](https://github.com/mackelab/LDNS)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Language-orange) ![](https://img.shields.io/badge/Motor-orange)
- eXponential FAmily Dynamical Systems (XFADS): Large-scale nonlinear Gaussian state-space modeling [[NeurIPS 2024](https://openreview.net/forum?id=Ln8ogihZ2S&noteId=UOrlEs2TjB)] [[GitHub](https://github.com/catniplab/xfads)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/WM-orange) ![](https://img.shields.io/badge/Motor-orange)
- <mark>Leveraging Generative Models for Unsupervised Alignment of Neural Time Series Data</mark> [[ICLR 2024](https://openreview.net/forum?id=9zhHVyLY4K)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Nonlinear manifolds underlie neural population activity during behaviour [[bioRxiv 2024](https://www.biorxiv.org/content/10.1101/2023.07.18.549575v3)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Mouse-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- GNOCCHI: Diffusion-Based Generation of Neural Activity from Disentangled Latent Codes [[arXiv 2024](https://arxiv.org/abs/2407.21195)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- <mark>Preserved neural dynamics across animals performing similar behaviour</mark> [[Nature 2023](https://www.nature.com/articles/s41586-023-06714-0)] [[GitHub](https://github.com/BeNeuroLab/2022-preserved-dynamics)] [[data](https://crcns.org/data-sets/motor-cortex/pmd-1)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Mouse-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- <mark>Extraction and Recovery of Spatio-Temporal Structure in Latent Dynamics Alignment with Diffusion Models</mark> [[NeurIPS 2023 spotlight](https://proceedings.neurips.cc/paper_files/paper/2023/hash/7abbcb05a5d55157ede410bb718e32d7-Abstract-Conference.html)] [[GitHub](https://github.com/yulewang97/ERDiff)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Linear Time GPs for Inferring Latent Trajectories from Neural Spike Trains [[ICML 2023](https://arxiv.org/abs/2306.01802)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Decision-orange)
- Real-time variational method for learning neural trajectory and its dynamics [[ICLR 2023](https://openreview.net/forum?id=M_MvkWgQSt)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Using adversarial networks to extend brain computer interface decoding accuracy over time [[eLife 2023](https://elifesciences.org/articles/84296#content)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- ODIN: Expressive dynamics models with nonlinear injective readouts enable reliable recovery of latent features from neural activity [[arXiv 2023](https://arxiv.org/abs/2309.06402v1)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- JGAT: a joint spatio-temporal graph attention model for brain decoding [[arXiv 2023](https://arxiv.org/abs/2306.05286)] [[GitHub](https://github.com/BRAINML-GT/JGAT)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/fMRI-green) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/WM-orange) ![](https://img.shields.io/badge/Motor-orange)
- <mark>AutoLFADS: A large-scale neural network training framework for generalized estimation of single-trial population dynamics</mark> [[Nature Methods 2022](https://www.nature.com/articles/s41592-022-01675-0)] [[GitHub](https://snel-repo.github.io/autolfads/)] [[data](https://dandiarchive.org/dandiset/000070)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Seeing the forest and the tree: Building representations of both individual and collective dynamics with transformers [[NeurIPS 2022](https://openreview.net/forum?id=5aZ8umizItU)] [[GitHub](https://github.com/nerdslab/EIT)] [[website](https://nerdslab.github.io/EIT/)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Stabilizing brain-computer interfaces through alignment of latent dynamics [[bioRxiv 2022](https://www.biorxiv.org/content/10.1101/2022.04.06.487388v2)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- NDT1: Representation learning for neural population activity with Neural Data Transformers [[Neurons, Behavior, Data analysis, and Theory 2021](https://arxiv.org/abs/2108.01210)] [[GitHub](https://github.com/snel-repo/neural-data-transformers)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- SwapVAE: Drop, Swap, and Generate: A Self-Supervised Approach for Generating Neural Activity [[NeurIPS 2021 oral](https://openreview.net/forum?id=ZRPRjfAF3yd)] [[GitHub](https://github.com/nerdslab/SwapVAE)] [[website](https://nerdslab.github.io/SwapVAE/)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- SBTT: Deep inference of latent dynamics with spatio-temporal super-resolution using selective backpropagation through time [[NeurIPS 2021](https://openreview.net/forum?id=9pt6F8w1Jgs)] [[GitHub](https://github.com/snel-repo/sbtt-demo)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Mouse-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Calcium-green) ![](https://img.shields.io/badge/Motor-orange) 
- Reverse engineering recurrent neural networks with Jacobian switching linear dynamical systems [[NeurIPS 2021](https://openreview.net/forum?id=od-00q5T2vB)] [[GitHub](https://github.com/jimmysmith1919/JSLDS_public)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Long-term stability of cortical population dynamics underlying consistent behavior [[Nature Neuroscience 2020](https://www.nature.com/articles/s41593-019-0555-4)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- pi-VAE: Learning identifiable and interpretable latent models of high-dimensional neural activity using pi-VAE [[NeurIPS 2020](https://proceedings.neurips.cc/paper/2020/hash/510f2318f324cf07fce24c3a4b89c771-Abstract.html)] [[GitHub](https://github.com/zhd96/pi-vae)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Rat-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange) ![](https://img.shields.io/badge/Navigation-orange)
- Rescuing neural spike train models from bad MLE [[NeurIPS 2020](https://arxiv.org/abs/2010.12362)] [[GitHub](https://github.com/diegoarri91/mmd-glm)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Enabling hyperparameter optimization in sequential autoencoders for spiking neural data [[NeurIPS 2019](https://arxiv.org/abs/1908.07896)] [[GitHub](https://github.com/snel-repo/lfads-cd/tree/master)] [[data](https://zenodo.org/records/583331)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Tree-Structured Recurrent Switching Linear Dynamical Systems for Multi-Scale Modeling [[ICLR 2019](https://arxiv.org/abs/1811.12386)] [[GitHub](https://github.com/catniplab/tree_structured_rslds)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Visual-orange)
- LFADS: Inferring single-trial neural population dynamics using sequential auto-encoders [[Nature Methods 2018](https://www.nature.com/articles/s41592-018-0109-9)] [[GitHub](https://github.com/tensorflow/models/tree/master/research/lfads)] [[Matlab codes](https://lfads.github.io/lfads-run-manager/)] ![](https://img.shields.io/badge/Human-blue) ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- Cortical population activity within a preserved neural manifold underlies multiple motor behaviors [[Nature Communications 2018](https://www.nature.com/articles/s41467-018-06560-z)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)
- A neural network that finds a naturalistic solution for the production of muscle activity [[Nature Neuroscience 2015](https://www.nature.com/articles/nn.4042)] ![](https://img.shields.io/badge/NHP-blue) ![](https://img.shields.io/badge/Ephys-green) ![](https://img.shields.io/badge/Motor-orange)


### Perspective and review (Total: 2)

- Computation Through Neural Population Dynamics [[Annual Review of Neuroscience 2020](https://www.annualreviews.org/content/journals/10.1146/annurev-neuro-092619-094115)]
- Latent Factors and Dynamics in Motor Cortex and Their Application to Brain–Machine Interfaces [[Journal of Neuroscience 2018](https://www.jneurosci.org/content/38/44/9390.abstract)]


## Benchmarks

- FALCON: Few-shot Algorithms for Consistent Neural Decoding (FALCON) Benchmark [[NeurIPS 2024 Datasets and Benchmarks Track](https://proceedings.neurips.cc/paper_files/paper/2024/hash/8c2e6bb15be1894b8fb4e0f9bcad1739-Abstract-Datasets_and_Benchmarks_Track.html)] [[GitHub](https://github.com/snel-repo/falcon-challenge)]
- Brain-to-Text Benchmark '24: Lessons Learned [[arXiv 2024](https://arxiv.org/abs/2412.17227)] [[website](https://eval.ai/web/challenges/challenge-page/2099/overview)]
- Neural Latents Benchmark '21: Evaluating latent variable models of neural population activity [[NeurIPS 2021 Datasets and Benchmarks Track](https://arxiv.org/abs/2109.04463)] [[website](https://neurallatents.github.io)] 

## Other Resources

- the NeuroAI arXiv [[website](https://www.neuroai.science)]
- CoSyNe 2025 tutorial "Transformers in Neuroscience" [[website](https://cosyne-tutorial-2025.github.io)]
- CoSyNe 2025 workshop "Building a foundation model for the brain" [[website](https://neurofm-workshop.github.io)]

## Open Challenges

**Neuro-foundation models require interdisciplinary collaboration**.
- <mark>Foundation model builders</mark>: building pretrained models
  - design FM models
  - build infrastructure
  - scaling laws
- <mark>Experimentalists</mark>: providing datasets
  - designing experiments
  - collecting data
  - testing hypotheses
- <mark>Machine learning experts</mark>: inventing tools for utilizing pretrained models
  - finetuning
  - continual learning
  - knowledge distillation
- <mark>Computational neuroscientists</mark>: providing domain knowledge & data science expertise
  - processing neural & behavioral data
  - proposing hypothesis


## Acknowledgements

This list is adapted from [Awesome Foundation Models for the Brain](https://github.com/deyingsong/awesome-brain-fm) by Deying Song, keeping the work that involves Utah-array recordings.

We thank the organizers, speakers, and participants of [CoSyNe 2025 workshop](https://neurofm-workshop.github.io) "_Building a foundation model for the brain_" for highlighting recent progress and offering valuable insights. This [repository](https://github.com/mazabou/awesome-neurofm) also provides references and insights.
