# Minecraft Bedrock Dedicated Server (BDS) on Debian 13.
FROM debian:trixie-slim

# Minecraft server zip version to get (only used the very first time)
ARG BDS_VERSION=1.26.66.1

ENV TZ=UTC
ENV LD_LIBRARY_PATH=/opt/bedrock

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl unzip tzdata gosu && rm -rf /var/lib/apt/lists/*

# The user the server runs as — no login shell, home is the server folder
RUN useradd -r -U -d /opt/bedrock -s /usr/sbin/nologin minecraft

WORKDIR /opt/bedrock

# minecraft.net wants a browser User-Agent before it hands over the zip
RUN curl -fL -A "Mozilla/5.0" -o server.zip "https://www.minecraft.net/bedrockdedicatedserver/bin-linux/bedrock-server-${BDS_VERSION}.zip" \
 && unzip -q server.zip \ 
 && rm server.zip \
 && chmod +x bedrock_server

# NetherNet (clients since Bedrock 26.60): players knock on TCP 19132, then play over UDP 19132.
# Delete any lines for these two settings, then add ours.
RUN sed -i -e '/^transport=/d' -e '/^server-udp-ports=/d' server.properties \
 && printf 'transport=nethernet\nserver-udp-ports=19132\n' >> server.properties

# Documentation only — docker-compose.yml uses the host's network
EXPOSE 19132/tcp 19132/udp

# Every start: give minecraft its files back (docker cp keeps a file's old owner), then run the server as minecraft
CMD ["sh", "-c", "chown -R minecraft:minecraft /opt/bedrock && exec gosu minecraft ./bedrock_server"]