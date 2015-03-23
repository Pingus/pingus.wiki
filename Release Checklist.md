Release Checklist
=================

- make sure all important strings are translatable

- run ./extract-po.sh && ./update-po.sh

- make sure that the game still runs after "make install"

- check NEWS, README, INSTALL.*

- remove log_tmp()

- check that 'extra' and 'test' build


Make a release
--------------

    cd data/po/
    ./extract-po.sh
    ./update-po.sh

    VERSION="$(cat VERSION)"
    TAG="v${VERSION}"
    git tag -s "${TAG}" -m "pingus ${TAG}"

    # Normal Source
    git archive --format=tar --prefix="pingus-${VERSION}/" ${TAG} | bzip2 -c > /tmp/pingus-${VERSION}.tar.bz2
    git push --tags


Stuff to do at all times
------------------------

- grep for all the FIXME's and '#if 0' and find those that might be
  important, add what you find to this TODO
