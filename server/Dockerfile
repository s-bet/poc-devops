# Minimal SSH + Git server based on Alpine
FROM alpine:3.20

RUN apk add --no-cache openssh git bash shadow     && adduser -D -s /bin/bash deploy     && mkdir -p /home/deploy/.ssh /srv/app/site     && chown -R deploy:deploy /home/deploy /srv/app/site     && chmod 700 /home/deploy/.ssh

# Basic sshd config
COPY sshd_config /etc/ssh/sshd_config

EXPOSE 22

CMD ["/usr/sbin/sshd","-D","-e"]
