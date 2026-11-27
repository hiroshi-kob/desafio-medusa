FROM kalilinux/kali-rolling

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    tnftp \
    medusa \
    metasploit-framework \
    postgresql-client \
    nmap \
    curl \
    wget \
    netcat-openbsd \
    iputils-ping \
    dnsutils \
    nano \
    procps \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

CMD ["tail", "-f", "/dev/null"]
