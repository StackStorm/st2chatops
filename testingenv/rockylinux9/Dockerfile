FROM rockylinux:9

# Install development tools
RUN yum -y module install nodejs:24

COPY docker-entrypoint.sh /entrypoint.sh
ENTRYPOINT [ "/entrypoint.sh" ]
