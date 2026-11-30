FROM jdk:latest
USER root
RUN sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources \
        && apt-get update \
        && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends openjdk-17-jdk jtreg7 dpkg-dev
WORKDIR /openjdk
RUN DEBIAN_FRONTEND=noninteractive apt-get source -d openjdk-17-jdk \
        && dpkg-source -x openjdk-17_*.dsc ./src
USER 584792
