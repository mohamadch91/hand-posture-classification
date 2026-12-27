# JupyterLab + Spark driver, with the same library versions as hoseinlook/jupyterlab-spark:3.0.0.
# That image contains x86 programs only. On an Apple Silicon Mac it runs under emulation and
# freezes when a notebook starts Spark, so this one is built for the computer it runs on.
FROM eclipse-temurin:8-jre AS java

FROM python:3.9-slim
COPY --from=java /opt/java/openjdk /opt/java
ENV JAVA_HOME=/opt/java PATH=/opt/java/bin:$PATH PYSPARK_PYTHON=python3
RUN pip install --no-cache-dir pyspark==3.0.0 numpy==1.24.0 pandas==1.5.2 matplotlib==3.6.2 \
        jupyterlab==3.6.8 nbconvert==7.2.6 ipykernel==6.19.0 matplotlib-inline==0.1.6
WORKDIR /opt/workspace
EXPOSE 8888 4040
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root", "--ServerApp.token="]
