FROM registry.fedoraproject.org/fedora:45

RUN dnf -y upgrade --refresh \
    && dnf -y install \
        git gcc gcc-c++ clang make cmake \
        pkgconf-pkg-config openssl-devel dbus-devel systemd-devel polkit-devel \
        webkit2gtk4.1-devel libappindicator-gtk3-devel librsvg2-devel libxdo-devel \
        dbus-daemon wget file rpm-build rpmdevtools rpm-sign gnupg2 jq \
        bluez bluez-obexd bluez-libs-devel \
    && dnf group install -y c-development \
    && dnf clean all

ENV PATH="/root/.cargo/bin:${PATH}"

RUN curl -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --component rustfmt,clippy \
    && rustup default stable

RUN cargo install --locked cargo-deny cargo-audit cargo-nextest cargo-fuzz git-cliff
