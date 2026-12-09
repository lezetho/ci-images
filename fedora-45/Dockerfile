FROM registry.fedoraproject.org/fedora:45

RUN dnf -y upgrade --refresh \
    && dnf -y install git gcc gcc-c++ make cmake \
    && dnf clean all
