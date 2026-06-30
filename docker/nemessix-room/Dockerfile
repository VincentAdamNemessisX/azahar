# This Dockerfile assumes that it is being built from the project root directory, e.g.:
# $ docker build -f docker/nemessix-room/Dockerfile -t nemessix-room .

# --- Builder ----------------
FROM opensauce04/azahar-build-environment:latest AS builder

RUN mkdir /var/azahar-src/
COPY ./ /var/azahar-src/

RUN mkdir ./builddir/
WORKDIR ./builddir/
RUN cmake /var/azahar-src -G Ninja \
                          -DENABLE_QT=OFF \
                          -DENABLE_GDBSTUB=OFF \
                          -DENABLE_TESTS=OFF \
                          -DENABLE_ROOM=ON \
                          -DENABLE_ROOM_STANDALONE=ON
RUN ninja
RUN mv ./bin/Release/nemessix-room /usr/local/bin/

# --- Final ------------------
FROM debian:trixie AS final

RUN apt-get update && apt-get -y full-upgrade
RUN apt-get install -y iputils-ping net-tools

COPY --from=builder /usr/local/bin/nemessix-room /usr/local/bin/nemessix-room
