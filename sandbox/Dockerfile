FROM python:3.12-slim
RUN groupadd --system sandboxgrp && \
useradd --system --gid sandboxgrp --shell /usr/sbin/nologin sandbox
USER sandbox
