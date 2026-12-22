FROM alpine:3.25
# 3.25 has no postgresql16-client; the 17 client dumps a PostgreSQL 16 server
# fine (pg_dump supports older servers). See changes_from_upstream.md.
# The alpine image is not rebuilt as often as its packages get security fixes
# (e.g. busybox), so pick up any pending updates at build time.
RUN apk upgrade --no-cache && apk add --no-cache postgresql17-client ca-certificates tzdata gettext rclone restic supercronic
COPY *.sh /usr/local/bin/
COPY crontab.template /etc/crontab.template
RUN chmod +x /usr/local/bin/*.sh
CMD ["entrypoint.sh"]
