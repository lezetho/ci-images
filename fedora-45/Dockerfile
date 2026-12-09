FROM registry.fedoraproject.org/fedora:45

RUN dnf -y upgrade --refresh --setopt=install_weak_deps=False \
    && dnf -y install --setopt=install_weak_deps=False \
        git gcc gcc-c++ make cmake curl ca-certificates \
    && dnf clean all \
    && rm -rf /var/cache/dnf/*
