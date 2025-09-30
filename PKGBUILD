pkgname=python-beniget
pkgver=0.4.2.post1
pkgrel=1
pkgdesc="A static analyzer for Python code"
arch=('x86_64')
url="https://github.com/serge-sans-paille/beniget"
license=('BSD-3-Clause')
depends=(
    'python'
    'python-gast'
)
makedepends=(
    'git'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(git+ssh://git@github.com/serge-sans-paille/beniget#tag=${pkgver})
sha256sums=(24d0257195e269d5ebf9d3dfcb0bb7dc336232712d09e3715dfc0bea1098392e)

build() {
    cd ${pkgname#*-}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
