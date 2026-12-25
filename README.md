# Canon ScanGear MP 2.20-1 source code and build instructions

## Original Canon ScanGear MP sources
The original Canon ScanGear MP sources have been downloaded from:
https://gdlp01.c-wss.com/gds/2/0100005532/01/scangearmp-source-2.20-1.tar.gz
and it contains the code for the following Canon PIXMA model series:

* MG2400
* MG2500
* MG3500
* MG5500
* MG6400
* MG6500
* MG7100
* P200

```text
Name: scangearmp-source-2.20-1.tar.gz
Size: 4622763 bytes
Last modified date: 17 lug 2013
Hashes:
   MD5: 8e8b2fed2baefde15fbd5314db0027f0  scangearmp-source-2.20-1.tar.gz
  SHA1: 0da09d4142e6515302c9d57531980bbb55b3aae4  scangearmp-source-2.20-1.tar.gz
SHA256: a5741c9f7219f02b68b53cd295d695a7782e070f7e681634f06cd15eefae2a6c  scangearmp-source-2.20-1.tar.gz
SHA512: 5ce44c83831be99d19f7d9c0323dcb5534e88cbb9855a2361ffd85815389532a052fcc165820610081bbffd78898cc35df700cbdb5a0104af96c5e3009c1782c  scangearmp-source-2.20-1.tar.gz
```

## How to build the binary package

```bash
docker build -t canon-build-env:13.8 .
docker run --rm -v $(pwd):/build -it -u $(id -u):$(id -g) canon-build-env:13.8
cd /build/scangearmp-source-2.20-1
dpkg-buildpackage --build=binary --unsigned-changes --unsigned-source
```

## Run from a docker container

```bash
(
    set -eu;
    USB=$(lsusb | awk '/Canon/ { print "/dev/bus/usb/"$2"/"$4}' | tr -d ':');
    XAUTH=$(mktemp);
    trap 'rm -f "$XAUTH"' EXIT;
    xauth nlist "$DISPLAY" | xauth -f "$XAUTH" nmerge -;
    test -s "$XAUTH" || { echo "No X11 authorization cookie for $DISPLAY" >&2; exit 1; };
    docker run --rm  -it \
        --name=scanner \
        --hostname "$(hostname)" \
        --user "$(id -u):$(id -g)" \
        --group-add "$(stat -c '%g' "$USB")" \
        --device "$USB:$USB:rw" \
        -e DISPLAY \
        -e XAUTHORITY=/tmp/container.xauth \
        -v $PWD:/work \
        -w /work \
        --mount "type=bind,src=$XAUTH,dst=/tmp/container.xauth,readonly" \
        --mount "type=bind,src=/tmp/.X11-unix,dst=/tmp/.X11-unix,readonly" \
        debian:13.8 bash;
)
```

In another terminal
```bash
docker exec -it -u 0:0 scanner bash -c 'apt-get update && apt-get install --yes ./scangearmp-common_2.20-1_amd64.deb ./scangearmp-mg2500series_2.20-1_amd64.deb'
```

In the first terminal
```bash
scangearmp
```

## Variables to set in ~/.quiltrc to work with quilt patches

This .quiltrc is already set in the Dockerfile in `/tmp/.quiltrc`,
it is not needed if you just build the package.

```bash
cat <<EOF >> ~/.quiltrc
QUILT_PATCHES=debian/patches
QUILT_SERIES=debian/patches/series
QUILT_DIFF_ARGS="--no-timestamps --no-index -pab"
QUILT_REFRESH_ARGS="--no-timestamps --no-index -pab"
QUILT_PATCH_OPTS="--reject-format=unified"
EOF
```

