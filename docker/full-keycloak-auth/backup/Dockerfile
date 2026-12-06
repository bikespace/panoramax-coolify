FROM alpine:3.25
# rclone, restic and supercronic come from Alpine's own packages, which are
# recent enough in 3.25 that no pinned upstream release binaries are needed.
# 3.25 has no postgresql16-client; the 17 client dumps a PostgreSQL 16 server
# fine (pg_dump supports older servers). See changes_from_upstream.md.
RUN apk add --no-cache postgresql17-client ca-certificates tzdata gettext rclone restic supercronic
COPY *.sh /usr/local/bin/
COPY crontab.template /etc/crontab.template
RUN chmod +x /usr/local/bin/*.sh
CMD ["entrypoint.sh"]
