# Source snapshot reconstruction

The compressed source snapshot is stored as five Git blobs because the GitHub connector payload limit prevents one large binary write.

From a clone of this repository, run:

    cat source_snapshot.tar.gz.part00 \
        source_snapshot.tar.gz.part01 \
        source_snapshot.tar.gz.part02 \
        source_snapshot.tar.gz.part03 \
        source_snapshot.tar.gz.part04 > source_snapshot.tar.gz
    tar -tzf source_snapshot.tar.gz | head

The resulting archive excludes generated caches, datasets, pretrained weights, raw outputs, and nested Git metadata as documented in `UPLOAD_OMISSIONS.md`.


## Refreshed snapshot

The latest workspace snapshot uses `source_snapshot_current.tar.gz.part00` through `source_snapshot_current.tar.gz.part04`. Reconstruct it with:

    cat source_snapshot_current.tar.gz.part00 source_snapshot_current.tar.gz.part01 source_snapshot_current.tar.gz.part02 source_snapshot_current.tar.gz.part03 source_snapshot_current.tar.gz.part04 > source_snapshot_current.tar.gz
