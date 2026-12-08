# Maintainer: ChromiumOS Arch Decoupling Project

pkgname=cros-crosvm
pkgver=0.1.0
pkgrel=1
pkgdesc='ChromeOS Virtual Machine Monitor'
arch=('x86_64')
url='https://chromium.googlesource.com/crosvm/crosvm'
license=('BSD-3-Clause')
depends=(
  'alsa-lib'
  'cros-minijail'
  'dtc'
  'libcap'
  'libusb'
  'libva'
  'libx11'
  'mesa'
  'openssl'
  'virglrenderer'
  'wayland'
)
makedepends=(
  'cargo'
  'clang'
  'cros-minijail'
  'git'
  'curl'
  'pkgconf'
  'protobuf'
  'rust'
  'wayland-protocols'
)
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform/crosvm" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform/crosvm"
    elif [[ -d "${CROS_LOCAL_SRC}/platform/crosvm" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform/crosvm"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform/crosvm" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform/crosvm"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=('0001-remove-cargo-minijail-path-patch.patch')
  sha256sums=('cb70b7978ea5903f0d282ac416e7859012ad36b12923d52e0981e905d39059f1')
else
  source=(
    'crosvm::git+https://chromium.googlesource.com/crosvm/crosvm#branch=main'
    '0001-remove-cargo-minijail-path-patch.patch'
  )
  sha256sums=(
    'SKIP'
    'cb70b7978ea5903f0d282ac416e7859012ad36b12923d52e0981e905d39059f1'
  )
fi

prepare() {
  local src_dir="${srcdir}/crosvm"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='./target' \
    -cf - . | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-remove-cargo-minijail-path-patch.patch"

  local minijail_src=""
  if [[ -n "${_local_src_dir}" ]]; then
    minijail_src="${_local_src_dir}/../minijail/rust"
  elif [[ -d "${srcdir}/crosvm/third_party/minijail/rust" ]]; then
    minijail_src="${srcdir}/crosvm/third_party/minijail/rust"
  else
    # Upstream crosvm no longer vendors the minijail crates; fetch them from
    # platform2 the same way the ChromiumOS tree provides them.
    rm -rf "${srcdir}/minijail-upstream"
    mkdir -p "${srcdir}/minijail-upstream"
    curl -fsSL --retry 3 \
      "https://chromium.googlesource.com/chromiumos/platform/minijail/+archive/refs/heads/main/rust.tar.gz" \
      | tar -xz -C "${srcdir}/minijail-upstream"
    minijail_src="${srcdir}/minijail-upstream"
  fi
  if [[ -z "${minijail_src}" || ! -d "${minijail_src}/minijail" || ! -d "${minijail_src}/minijail-sys" ]]; then
    echo "ERROR: minijail rust crates not found under ${minijail_src:-<empty>}" >&2
    return 1
  fi
  rm -rf "${srcdir}/minijail-rust"
  mkdir -p "${srcdir}/minijail-rust"
  tar -C "${minijail_src}" -cf - minijail minijail-sys | tar -C "${srcdir}/minijail-rust" -xf -
  printf 'minijail = { path = "%s" }\n' "${srcdir}/minijail-rust/minijail" >> "${srcdir}/work/Cargo.toml"
}

build() {
  cd "${srcdir}/work"

  export RUSTUP_HOME="${RUSTUP_HOME:-/opt/rustup}"
  export CARGO_HOME="${srcdir}/cargo-home"
  export CARGO_TARGET_DIR="${srcdir}/target"
  export RUSTUP_TOOLCHAIN=stable

  cargo build \
    --release \
    --package crosvm \
    --no-default-features \
    --features audio,gpu,usb,virgl_renderer,x,net,slirp
}

package() {
  install -Dm755 "${srcdir}/target/release/crosvm" "${pkgdir}/usr/bin/crosvm"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
