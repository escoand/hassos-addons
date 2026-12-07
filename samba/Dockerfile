FROM ghcr.io/home-assistant/base:3.25

# renovate: datasource=repology depName=alpine_3_25/samba-server versioning=loose
ENV SAMBA_VERSION=4.23.10-r0

RUN apk --no-cache add samba-server=${SAMBA_VERSION}

COPY run.sh / 
RUN chmod a+x /run.sh 
  
CMD [ "/run.sh" ]
