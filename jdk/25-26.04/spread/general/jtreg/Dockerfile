FROM jdk:latest
USER root
COPY nsswitch.conf /etc/nsswitch.conf
RUN sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources \
        && apt-get update \
        && DEBIAN_FRONTEND=noninteractive apt-get install -y openjdk-25-jdk jtreg8 dpkg-dev
WORKDIR /openjdk
RUN DEBIAN_FRONTEND=noninteractive apt-get source -d openjdk-25-jdk \
        && dpkg-source -x openjdk-25_*.dsc ./src
USER 584792
