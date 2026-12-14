FROM rockylinux:10

RUN yum -y install gcc-c++ make git libicu-devel rpmdevtools

RUN yum -y install systemd-rpm-macros

# Install node
RUN yum -y install nodejs24 nodejs24-npm && \
    ln -s node-24 /usr/bin/node && \
    ln -s npm-24 /usr/bin/npm && \
    ln -s npx-24 /usr/bin/npx

# Install python3 for gyp
RUN yum -y install python3

# Upgrade gyp to a python3 compatible version
RUN npm install -g node-gyp@latest

# Downgrade npm
RUN npm install -g npm@6

COPY docker-entrypoint.sh /entrypoint.sh
ENTRYPOINT [ "/entrypoint.sh" ]
