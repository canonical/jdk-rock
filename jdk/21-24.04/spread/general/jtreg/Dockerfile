FROM jdk:latest
USER root
RUN sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources \
        && apt-get update \
        && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends openjdk-21-jdk jtreg8 dpkg-dev
WORKDIR /openjdk
RUN DEBIAN_FRONTEND=noninteractive apt-get source -d openjdk-21-jdk \
        && dpkg-source -x openjdk-21_*.dsc ./src
USER 584792
