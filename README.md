
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt install -y \
    ttyd curl wget nano git python3 sudo htop neofetch \
    && rm -rf /var/lib/apt/lists/*

EXPOSE 10000

# Change admin:YourStrongPassword before deploying
CMD ["ttyd", "-p", "10000", "-W", "-c", "admin:YourStrongPassword", "bash"]
