FROM docker.io/dessalines/lemmy:0.19.22@sha256:313babf09eff312200e5e21db77a80e090adacb9a34cbb478b53fff558f95716

USER root
COPY lemmy/entrypoint.sh /usr/local/bin/railway-lemmy-entrypoint
RUN chmod 0755 /usr/local/bin/railway-lemmy-entrypoint \
    && mkdir -p /config \
    && chown -R lemmy:lemmy /config
USER lemmy

ENTRYPOINT ["/usr/local/bin/railway-lemmy-entrypoint"]
