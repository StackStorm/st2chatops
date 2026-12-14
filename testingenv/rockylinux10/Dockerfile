FROM rockylinux:10

# Install development tools
RUN yum -y install nodejs24 nodejs24-npm && \
    ln -s node-24 /usr/bin/node && \
    ln -s npm-24 /usr/bin/npm && \
    ln -s npx-24 /usr/bin/npx

COPY docker-entrypoint.sh /entrypoint.sh
ENTRYPOINT [ "/entrypoint.sh" ]
