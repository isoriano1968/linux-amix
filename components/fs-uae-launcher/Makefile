# FS-UAE Launcher 3.2.35: the graphical front end of FS-UAE, from Frode
# Solheim's release tarball.  Debian and Ubuntu dropped the package and the
# upstream PPA stops at 3.0.5 for Ubuntu 20.10, so Ubuntu 26.04 has fs-uae
# 3.2.35 but no launcher.  The install steps follow the debian/ directory in
# the tarball (programs under /usr/share/fs-uae-launcher, the bundled OpenGL
# copy replaced by the system's python3-opengl).
NAME      = fs-uae-launcher
VERSION   = 3.2.35
ARCH      = all
SECTION   = otherosfs
# from the tarball's debian/control; python3-lhafile is only needed for LHA
# archives (WHDLoad) and is not in Ubuntu 26.04, so it is recommended only
DEPENDS   = python3 (>= 3.9), python3-opengl, python3-pyqt6, python3-requests, \
	python3-setuptools, fs-uae (>= 3.2)
RECOMMENDS = python3-lhafile
SUMMARY   = launcher and configuration program for FS-UAE

SOURCES   = fsl
URL_fsl   = https://github.com/FrodeSolheim/fs-uae-launcher/releases/download/v3.2.35/fs-uae-launcher-3.2.35.tar.xz
FILE_fsl  = fs-uae-launcher-3.2.35.tar.xz
SHA256_fsl = cdfd74cd99281931a904340d414c7ebc44ddbdd0d0d599b3eb9818d58105dc25
DIR_fsl   = fs-uae-launcher-3.2.35

# message catalogues
define BUILD
$(MAKE) -C $(SRC_fsl) mo
endef

# no byte-compiling here: .pyc files would carry the build directory; Python
# writes its caches in the user's home at run time
define INSTALL
cd $(SRC_fsl) && PYTHONDONTWRITEBYTECODE=1 $(PYTHON) setup.py install --root=$(PROTO) \
	--install-lib=/usr/share/fs-uae-launcher --install-scripts=/usr/share/fs-uae-launcher \
	--no-compile
$(MAKE) -C $(SRC_fsl) DESTDIR=$(PROTO) prefix=/usr install-data
rm -rf $(PROTO)/usr/share/fs-uae-launcher/OpenGL
install -d $(PROTO)/usr/bin
ln -sf ../share/fs-uae-launcher/fs-uae-launcher $(PROTO)/usr/bin/fs-uae-launcher
find $(PROTO) \( -name '*.pyc' -o -name __pycache__ -o -name '*.egg-info' \) -prune -exec rm -rf {} +
endef

include ../../make-rules/component.mk
