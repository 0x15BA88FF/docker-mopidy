FROM debian:bullseye-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends wget ca-certificates 

RUN wget https://github.com/badaix/snapcast/releases/download/v0.32.3/snapserver_0.32.3-1_amd64_bullseye.deb -O /tmp/snapserver.deb \
    && apt-get update && apt-get install -y /tmp/snapserver.deb 

RUN wget https://github.com/badaix/snapweb/releases/download/v0.7.0/snapweb_0.7.0-1_all.deb -O /tmp/snapweb.deb \
    && apt-get update && apt-get install -y /tmp/snapweb.deb 

RUN rm /tmp/snapweb.deb \
    && rm /tmp/snapserver.deb \
    && rm -rf /var/lib/apt/lists/* 

EXPOSE 1704 1705 1780

CMD ["snapserver", "-c", "/etc/snapserver.conf"]
