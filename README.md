# Venkatesh Joshi
MS in Bioinformatics, Indiana University, Indianapolis, USA                                              2025-2027.

Graduate Research Assistant at [AIMedLab](https://shiradkar.lab.iu.edu)                                  2025-Present.

Dual Degree in Biotechnology and Biochemical Engineering, IIT Kharagpur, West Bengal, India              2015-2020.



## Konichiwa guys,
 This is a blog of the work I pursued in the past 2 years. I am currently working through my masters in Bioinformatics from Indiana University. I am currently exploring the field of medical imaging focussing on histopahology vision language framework and also spatial genomics and transcriptomics. I am also working towards a multimodal integration of vision, morhplogical characteristics and genomics signature for prostate cancer. Overall my interest lies in exploring the use computer vision in disease prognosis and diagnosis as well as towards making sense of the genomic signatures when connected with these vision and morphological characteristics in a n-dimensional vector space.

##### I will be sharing the articles that I found interesting, worth reading and also what my insights were from each of the articles that I came across. I would also be sharing my view on what would be the best workflow when working with digital pathology.


### Work Published and Submitted:
1. [SPIE](https://github.com/ShogoMakishima22/ShogoMakishima22.github.io/blob/b8430a57a4f9575070ae7c4f1d42ee94da326736/final2.pdf)
2. [IUSCC Cancer Symposium Poster Presentation: Poster #122](https://cancer.iu.edu/pdf/crd/abstracts/2026_crd_abstract_book.pdf)
3. [CoModeration of Session on Cancer Treatments](https://cancer.iu.edu/education/events/cancer_burden_across_indiana.html)

## Getting Started:
### Topics you need to know before starting working on medical imaging:

### 1.Mathematics:
       a. Vectors and Dimensions
       b. Linear Algebra
       c. Partial Differential Equations
       d. Numerical Solutions of PDE
       e. Probability and Statistics
       f. Stochastic processes

### 2. Computer Science:
       a. Python 101
       b. Data Structures and Algorithms 101
       c. Computer Vision 101
       d. Working with libraries like CV2, PyTorch, tiatoolbox, OpenCv etc.

### 3. Biological Sciences:
       a. Human Anatomy 101
       b. Cell and Molecular Biology 101
       c. Molecular Genetics 101
       d. Bioinformatics 101
       e. Working with Gene Sequencing Data 101



## Workflow:

#### Before starting working on the workflow make sure to signup using your university or institution account on [HuggingFace](https://huggingface.co).

##### Now when we are looking at any Whole Mount Image or Prostate Biopsies the first step as a part of ensuring a smooth working of the pipeline built is inspecting the Whole Slide Image(WSI) or whole mounts. This is done in following steps:
      1. Check the MetaData of WSI.
      2. Look for the type of scanner used.(Aperio/Motic or Huron are the most common ones).
      3. Software used to exract this Image and storage(eg. ImageScope, Qupath etc.)
      4. Look for variables pointing out to resolution. 
      5. The variables don't usually show up as 20x or 40x magnification. The unit of measurement is in microns per pixel, if the value is close to 0.25 then it's a 40x, if it's around 0.5 then the magnification lies at 20x.
      6. Check for the color space in which the Image is captured (eg. RGB or RGBA).
      7. Check for the levels of the WSI. A WSI is a solid object hence the images are captured at various levels and then overlayed in a pyramidal form.
      8. The processing changes vastly based on the number of levels of WSI. We need to pick the level based on our need.
      9. Check the resolution of the image the number of pixels depend on the total resolution of the image.


### Vision Features:
a. Preprocessing:
   1. [Patch Extraction](https://github.com/smujiang/WSITools/blob/5f47fa7e3e7506b919330d5da56aa5db8987265e/docs/patch_extraction/patch_extraction.md)
   2. [Color Normalisation](https://github.com/rendeirolab/stainx)
   3. Patch Stitching(Optional)

b. Feature Extraction:
   1. [UNI/UNI-2](https://huggingface.co/MahmoodLab/UNI2-h)
   2. [CONCH](https://huggingface.co/MahmoodLab/CONCH)
   3. [MIL](https://github.com/bmi-imaginelab/GECKO):

      i. Morphological Concepts

      ii. Genomics RNA seq analysis
      
c. Classification
    1. Binary Classifier
    2. MILClassifier
    
e. Inference

    1. Attention Mechanism

    2. Statistical Tests:
      i. Hypothesis Testing
      ii. Wilcoxon Rank Test


## Articles for deeper understanding:

### Computational Foundational Work and Computer Vision Foundational Papers:
  a. [CLIP_foundational_paper](https://arxiv.org/abs/2103.00020)
  b. [CNN Review in Computer Vision](https://link.springer.com/article/10.1007/s10462-024-10721-6)
  c. [Holistically Nested Edge Detection](https://arxiv.org/abs/1504.06375)
  d. [Review paper on use of ViT in CV](https://ieeexplore.ieee.org/document/11007557)
  e. [EDTER](https://arxiv.org/abs/2203.08566)
  f. [Sim_VLM](https://arxiv.org/abs/2108.10904)
  g. [Context Aware Padding](https://arxiv.org/abs/2109.07854)
  h. [Coca](https://arxiv.org/abs/2205.01917)
  i. [CLIP-IT](https://ieeexplore.ieee.org/document/11491958)
  j. [Bi-directional Cascade Edge Detection](https://arxiv.org/pdf/1902.10903)

### Histopathology:
  k. [Feature Normalization](https://arxiv.org/abs/2503.19545) 
  l. [Survey on Foundational Models](https://arxiv.org/abs/2501.15724)
  m. [Fine Tuning Foundational Models](https://arxiv.org/abs/2607.22861)
  n. [CONCH](https://www.nature.com/articles/s41591-024-02856-4)
  o. [GECKO](https://arxiv.org/abs/2504.01009)
  p. [HoverNet](https://arxiv.org/abs/1812.06499)
  q. [NetAct](https://pubmed.ncbi.nlm.nih.gov/36575445/)
  r. [SPARK](https://www.nature.com/articles/s41591-026-04357-y)
  s. [TITAN](https://www.nature.com/articles/s41591-025-03982-3)
  t. [TANGLE](https://arxiv.org/pdf/2405.11618)
  u. [Label Free concept map MIL](https://arxiv.org/abs/2501.02922)

  ### Spatial Genomics, ScRNA, BulkRNA and Pathway Analysis:
  v. [SpatialScope](https://www.nature.com/articles/s41467-023-43629-w)
  w. [BulkRNA to Spatial Transcriptomics](https://link.springer.com/article/10.1186/s40246-025-00884-w)
  x. [Bulk RNA and Spatial Transcriptomics on Cancer](https://onlinelibrary.wiley.com/doi/full/10.1111/cas.70413)
  y. [Latent Encoder of Bulk RNA seqdata bMAE](https://www.biorxiv.org/content/10.64898/2026.03.03.709470v1)
  
  
  ### New Mutlimodal Papers:
  z. [rnaseq and wsi](https://www.biorxiv.org/content/10.1101/2025.11.24.689710v1)
  aa. [ConceptCLIP](https://www.nature.com/articles/s41551-026-01764-x)
  bb. [Causality in Biomarkers](https://www.nature.com/articles/s41551-026-01616-8)
  cc. [Overview](https://link.springer.com/article/10.1007/s12325-025-03212-9)
  dd. [HEIST](https://arxiv.org/abs/2506.11152)

  ### Clinical Applicability of MultiModal Prognosis and Diagnosis:
  ee. [VLM survival_analysis_for_clincial_outcomes](https://arxiv.org/abs/2409.09369)
  ff. [Gleason_Grade_Group_Identifier](https://link.springer.com/chapter/10.1007/978-3-032-05182-0_19)
  gg. [Non_DL_clinical outcome prediction_for_cancer](https://www.nature.com/articles/s41698-021-00174-3)


  


## Remaining Profiles: 

### 1. [Linkedin](https://www.linkedin.com/in/venkatesh-joshi-256b74125/?isSelfProfile=true) 
### 2. [Resume](https://github.com/ShogoMakishima22/ShogoMakishima22.github.io/blob/8fe8c0c08d8dc95253265ecc87a768a40b931180/Copy%20of%20Resume_CV%20(1).pdf)
