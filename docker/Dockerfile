# PowerDNS-Admin image for modulo.gl: upstream source, our own packaging.
# Rocky Linux 10 + EPEL python3.13 (the Python upstream pins in its own image).

# --- builder: venv with native extensions, prebuilt frontend assets -------------
FROM quay.io/rockylinux/rockylinux:10 AS builder

ENV FLASK_APP=powerdnsadmin/__init__.py \
    PATH=/opt/venv/bin:${PATH}

# First update brings a current rocky-repos, which defines the opt-in "security" repo.
RUN dnf -y update \
    && dnf -y --enablerepo=security update \
    && dnf -y install epel-release dnf-plugins-core \
    && dnf config-manager --set-enabled crb \
    && dnf -y install \
        gcc make pkgconf-pkg-config \
        python3.13 python3.13-devel \
        libffi-devel openssl-devel \
        mariadb-connector-c-devel libpq-devel \
        openldap-devel cyrus-sasl-devel \
        libxml2-devel libxslt-devel xmlsec1-devel xmlsec1-openssl-devel \
        nodejs npm \
    && dnf clean all

WORKDIR /app
COPY ./requirements.txt /app/
RUN python3.13 -m venv /opt/venv \
    && pip install --no-cache-dir -r requirements.txt

# Same asset steps as upstream's docker/common/Dockerfile.app.
COPY . /app
RUN (command -v corepack >/dev/null || npm install -g corepack@0.37.0) \
    && corepack enable \
    && yarn install --immutable --inline-builds \
    && rm -rf /app/powerdnsadmin/static/node_modules \
    && ln -s ../../node_modules /app/powerdnsadmin/static/node_modules \
    && PDA_ALLOW_INSECURE_SECRETS=1 SESSION_TYPE=filesystem \
        SQLALCHEMY_DATABASE_URI=sqlite:///:memory: flask assets build \
    && rm /app/powerdnsadmin/static/node_modules \
    && mkdir -p /app/powerdnsadmin/static/node_modules/@fortawesome/fontawesome-free \
    && cp -a /app/node_modules/@fortawesome/fontawesome-free/webfonts \
        /app/powerdnsadmin/static/node_modules/@fortawesome/fontawesome-free/ \
    && rm -rf /app/node_modules /app/.yarn/install-state.gz /root/.cache /root/.yarn /root/.npm \
    && chmod -R g+rX /app  # runtime user reads the webassets cache via group pda

# --- runtime ------------------------------------------------------------------
FROM quay.io/rockylinux/rockylinux:10 AS runtime

ENV FLASK_APP=powerdnsadmin/__init__.py \
    PATH=/opt/venv/bin:${PATH} \
    POWERDNSADMIN_ASSETS_PREBUILT=1

RUN dnf -y update \
    && dnf -y --enablerepo=security update \
    && dnf -y install epel-release \
    && dnf -y install \
        python3.13 \
        libffi openssl-libs \
        mariadb-connector-c libpq \
        openldap cyrus-sasl-lib \
        libxml2 libxslt xmlsec1 xmlsec1-openssl \
    && dnf clean all \
    && groupadd --system pda \
    && useradd --system -g pda -d /app -s /sbin/nologin pda

WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
# Code owned by root, readable by pda: the app cannot modify itself.
COPY --from=builder --chown=root:pda /app /app
COPY ./docker/entrypoint.sh /usr/local/bin/entrypoint.sh

EXPOSE 8080/tcp
USER pda
HEALTHCHECK --interval=10s --timeout=5s --start-period=60s --retries=5 \
    CMD python3.13 -c "import sys,urllib.request; sys.exit(urllib.request.urlopen('http://127.0.0.1:8080/healthcheck', timeout=4).status != 200)"
ENTRYPOINT ["entrypoint.sh"]
CMD ["gunicorn", "powerdnsadmin:create_app()"]
