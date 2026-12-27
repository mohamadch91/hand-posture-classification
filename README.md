# Recognising hand postures from unlabeled motion-capture markers

Course project for *Big Data Analytics and Text Mining, Module 2*, University of Bologna.

**Authors:** Mohammad Choupan and Sara Tajernia

A glove with reflective markers is recorded by motion-capture cameras. Each record is a set of 3 to 12 points in 3D, and nothing says which point belongs to which finger. We classify each record into one of five postures (Fist, Stop, Point1, Point2, Grab) with five Spark ML algorithms, and test them on people who are not in the training data. We also group the records with K-Means, written by hand with map and reduce steps on Spark.

## Results

| Model | Accuracy on 3 test users | Macro-F1 on 3 test users | Mean accuracy, leaving one user out (14 users) |
|---|---|---|---|
| Baseline (most frequent class) | 20.0% | 0.067 | |
| Logistic Regression | 82.8% | 0.819 | 83.8% |
| Linear SVM | 75.5% | 0.728 | 81.4% |
| **Random Forest** | **90.0%** | **0.896** | **86.8%** |
| Gradient-Boosted Trees | 86.8% | 0.862 | 80.6% |
| Multilayer Perceptron | 75.8% | 0.730 | 85.3% |

K-Means does not use the labels, so it is not in this table. With K = 5, one cluster is mostly Grab, one mostly Stop and one mostly Fist, while the other two mix the pointing postures and part of Stop (purity 0.67, adjusted Rand index 0.46). Our implementation reaches the same loss as the K-Means included in Spark.

With a random split of the records the same classifiers reach 93% to 99.7%, because records of the same person are near copies. We therefore split by user. The notebook compares both.

## Project structure

```
notebooks/hand_posture_classification.ipynb   the project: data, exploration, models, results, discussion
slides/hand_posture_classification.pptx       slides for the presentation, with speaker notes
docker/docker-compose.yml                     Hadoop and Spark cluster
docker/hadoop.env                             Hadoop settings
docker/spark/Dockerfile                       Spark and JupyterLab image
docker/spark/requirements.txt                 Python libraries installed in that image
results/                                      tables (CSV) and figures (PNG) written by the notebook
data/                                         created by the notebook, not in the repository
```

## How to run

You need [Docker](https://docs.docker.com/get-docker/) with 8 GB of memory or more (we used 16 GB). In Docker Desktop, set it in *Settings > Resources*.

**1. Start the cluster** from the project folder. The first start downloads and builds the images, which takes a few minutes.

```bash
docker compose -f docker/docker-compose.yml up -d --build
```

**2. Open the notebook** at <http://localhost:8888/lab/tree/notebooks/hand_posture_classification.ipynb>.

**3. Run it** with *Run > Run All Cells*. The notebook downloads the dataset, copies it to HDFS and trains the models. The full run took 33 minutes on our machine. Results can change a little from run to run, most of all for the Multilayer Perceptron.

The project folder is mounted in JupyterLab, so a notebook saved in JupyterLab is also saved in this folder.

| Page | Address |
|---|---|
| JupyterLab | <http://localhost:8888> |
| Spark master | <http://localhost:8080> |
| HDFS namenode | <http://localhost:9870> |
| Spark application (while the notebook runs) | <http://localhost:4040> |

**4. Stop the cluster** when you finish:

```bash
docker compose -f docker/docker-compose.yml down
```

## Experimental setting

| | |
|---|---|
| Physical machine | Apple M4 Pro, 12 cores (8 performance and 4 efficiency, up to 4.5 GHz), 24 GB RAM |
| Virtual machine | 1 (Docker Desktop, Linux), 12 cores, 15.6 GB RAM |
| Storage | HDFS 3.2.1: 1 namenode, 2 datanodes |
| Computation | Spark 3.0.0 standalone: 1 master, worker 1 with 5 cores and 4 GB, worker 2 with 2 cores and 2 GB |
| Spark executors | 2, with 1.2 GB each, 7 cores in total |

The cluster follows the setup of HW3 in [mohamadch91/cloudComputing-HWs](https://github.com/mohamadch91/cloudComputing-HWs/tree/hw-3/HW3). HDFS uses the [Big Data Europe](https://github.com/big-data-europe/docker-hadoop) images. There is no official Docker image for Spark 3.0.0, so ours is built from the [Apache release](https://archive.apache.org/dist/spark/spark-3.0.0/) and checks its published checksum.

## Dataset citation

> Gardner, A., Selmic, R., & Kanno, J. (2014). *Motion Capture Hand Postures* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG86

The dataset is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). It has 78,095 records and 36 coordinates. Changes we make: we remove the dummy first record and compute 30 features from each set of markers.

The papers that analysed the dataset are listed at the end of the notebook and of the slides.
