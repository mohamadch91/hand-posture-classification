# Recognising hand postures from unlabeled motion-capture markers

Course project for *Big Data Analytics and Text Mining, Module 2*, University of Bologna.

**Authors:** [Author names]

A glove with reflective markers is recorded by motion-capture cameras. Each record is a set of 3 to 12 points in 3D, and nothing says which point belongs to which finger. We classify each record into one of five postures (Fist, Stop, Point1, Point2, Grab) with three Spark ML algorithms, and test them on people who are not in the training data.

## Results

| Model | Accuracy on 3 test users | Macro-F1 on 3 test users | Mean accuracy, leaving one user out (14 users) |
|---|---|---|---|
| Baseline (most frequent class) | 20.0% | 0.067 | |
| Logistic Regression | 82.8% | 0.819 | 83.8% |
| **Random Forest** | **90.0%** | **0.895** | **87.6%** |
| Multilayer Perceptron | 80.3% | 0.783 | 79.6% |

With a random split of the records the same models reach 96% to 99.8%, because records of the same person are near copies. We therefore split by user. The notebook compares both.

## Project structure

```
notebooks/hand_posture_classification.ipynb   the project: data, exploration, models, results, discussion
slides/hand_posture_classification.pptx       slides for the presentation, with speaker notes
docker/docker-compose.yml                     Hadoop and Spark cluster
docker/hadoop.env                             Hadoop settings
docker/spark/Dockerfile                       Spark and JupyterLab image
results/                                      tables (CSV) and figures (PNG) written by the notebook
requirements.txt                              libraries for running without Docker
data/                                         created by the notebook, not in the repository
```

## How to run

### With the Docker cluster

You need Docker with about 8 GB of memory. The first start builds the Spark image and takes a few minutes.

```bash
docker compose -f docker/docker-compose.yml up -d --build
```

Open <http://localhost:8888/lab/tree/notebooks/hand_posture_classification.ipynb> and choose *Run > Run All Cells*. The notebook downloads the dataset, copies it to HDFS and trains the models. The full run took 6.3 minutes on our machine.

The project folder is mounted in JupyterLab, so a notebook saved in JupyterLab is also saved in this folder.

| Page | Address |
|---|---|
| JupyterLab | <http://localhost:8888> |
| Spark master | <http://localhost:8080> |
| HDFS namenode | <http://localhost:9870> |
| Spark application (while the notebook runs) | <http://localhost:4040> |

To stop the cluster:

```bash
docker compose -f docker/docker-compose.yml down
```

### Without Docker

You need Python 3.10 and Java 21. The notebook finds no Spark master and uses Spark in local mode.

```bash
pip install -r requirements.txt
```

```bash
jupyter lab notebooks/hand_posture_classification.ipynb
```

Results can differ slightly from the cluster, because the Spark version is different.

## Experimental setting

| | |
|---|---|
| Physical machine | Apple M4 Pro, 12 cores (8 performance and 4 efficiency, up to 4.5 GHz), 24 GB RAM |
| Virtual machine | 1 (Docker Desktop, Linux), 12 cores, 7.65 GB RAM |
| Storage | HDFS 3.2.1: 1 namenode, 2 datanodes |
| Computation | Spark 3.0.0 standalone: 1 master, worker 1 with 5 cores and 4 GB, worker 2 with 2 cores and 2 GB |
| Spark executors | 2, with 2 GB each, 7 cores in total |

The cluster follows the setup of HW3 in [mohamadch91/cloudComputing-HWs](https://github.com/mohamadch91/cloudComputing-HWs/tree/hw-3/HW3). HDFS uses the [Big Data Europe](https://github.com/big-data-europe/docker-hadoop) images. There is no official Docker image for Spark 3.0.0, so ours is built from the [Apache release](https://archive.apache.org/dist/spark/spark-3.0.0/) and checks its published checksum.

## Dataset citation

> Gardner, A., Selmic, R., & Kanno, J. (2014). *Motion Capture Hand Postures* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG86

The dataset is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). It has 78,095 records and 36 coordinates. Changes we make: we remove the dummy first record and compute 30 features from each set of markers.

The papers that analysed the dataset are listed at the end of the notebook and of the slides.
