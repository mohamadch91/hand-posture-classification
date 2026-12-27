# One image for the Spark master, the Spark workers and JupyterLab (the driver).
# Spark is the official Apache release, checked against the checksum Apache publishes.
# Everything is built for the computer it runs on, so nothing Spark does is emulated.
FROM eclipse-temurin:8-jre AS java

FROM python:3.9-slim
COPY --from=java /opt/java/openjdk /opt/java
ENV JAVA_HOME=/opt/java SPARK_HOME=/opt/spark PYSPARK_PYTHON=python3 PYSPARK_DRIVER_PYTHON=python3 \
    PYTHONPATH=/opt/spark/python:/opt/spark/python/lib/py4j-0.10.9-src.zip \
    PATH=/opt/java/bin:/opt/spark/bin:$PATH
# Download Spark and check it
RUN python3 - <<'PY'
import hashlib, tarfile, urllib.request
url = "https://archive.apache.org/dist/spark/spark-3.0.0/spark-3.0.0-bin-hadoop3.2.tgz"
sha512 = ("bfe45406c67cc4ae00411ad18cc438f51e7d4b6f14eb61e7bf6b5450897c2e8d"
          "3ab020152657c0239f253735c263512ffabf538ac5b9fffa38b8295736a9c387")
urllib.request.urlretrieve(url, "/tmp/spark.tgz")
assert hashlib.sha512(open("/tmp/spark.tgz", "rb").read()).hexdigest() == sha512, "checksum mismatch"
tarfile.open("/tmp/spark.tgz").extractall("/opt")
PY
RUN mv /opt/spark-3.0.0-bin-hadoop3.2 /opt/spark && rm /tmp/spark.tgz

# Python libraries. This step comes last, so changing them does not download Spark again.
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt

WORKDIR /opt/workspace
