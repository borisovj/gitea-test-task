FROM debian:13

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y \
      python3 \
      python3-pip \
      python3-venv \
      git \
      openssh-client \
      sshpass \
      ca-certificates && \
    rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/ansible && \
    /opt/ansible/bin/pip install --upgrade pip && \
    /opt/ansible/bin/pip install ansible==12.0.0

ENV PATH="/opt/ansible/bin:${PATH}"

COPY requirements.yml /tmp/requirements.yml

RUN ansible-galaxy collection install \
    -r /tmp/requirements.yml

WORKDIR /ansible

CMD ["/bin/bash"]