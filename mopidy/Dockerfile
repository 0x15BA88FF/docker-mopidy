FROM debian:bullseye-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        wget gnupg ca-certificates python3-pip python3-setuptools python3-wheel \
        gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
        gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly \
        gstreamer1.0-libav \
    && mkdir -p /etc/apt/keyrings \
    && wget -q -O /etc/apt/keyrings/mopidy-archive-keyring.gpg https://apt.mopidy.com/mopidy.gpg \
    && wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/bullseye.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends mopidy 

RUN pip3 install --no-cache-dir Mopidy-Iris 

RUN apt-get update && apt-get install -y --no-install-recommends \
    mopidy-mpd 

RUN mkdir -p /etc/mopidy

EXPOSE 6680 6600

CMD ["mopidy", "--config", "/etc/mopidy/mopidy.conf"]
