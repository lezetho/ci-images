FROM registry.fedoraproject.org/fedora:45

RUN dnf -y upgrade --refresh --setopt=install_weak_deps=False \
    && dnf -y install --setopt=install_weak_deps=False \
        git gcc gcc-c++ clang make cmake binutils \
        pkgconf-pkg-config openssl-devel dbus-devel systemd-devel polkit-devel \
        webkit2gtk4.1-devel libappindicator-gtk3-devel librsvg2-devel libxdo-devel \
        dbus-daemon wget file rpm-build rpmdevtools rpm-sign gnupg2 jq \
        bluez bluez-obexd bluez-libs-devel \
    && dnf clean all \
    && rm -rf /var/cache/dnf/*

ENV PATH="/root/.cargo/bin:${PATH}"

RUN curl -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --component rustfmt,clippy \
    && rustup default stable \
    && rm -rf /root/.rustup/downloads /root/.rustup/tmp

RUN curl -L --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.sh | bash \
    && cargo binstall -y --locked cargo-deny cargo-audit cargo-nextest cargo-fuzz git-cliff \
    && strip /root/.cargo/bin/* 2>/dev/null || true \
    && rm -rf /root/.cargo/registry /root/.cargo/git /tmp/*
