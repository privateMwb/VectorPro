# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:776070a6a2331b61aa17e6951ba7318be1a1a3df9f3c3228e83151b06a0cc7dd

COPY . $SRC/VectorPro
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/VectorPro
