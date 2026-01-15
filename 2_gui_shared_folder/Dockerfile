# Base image
FROM ubuntu:22.04

# Avoid interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Install a simple GUI application (gedit) and X11 support
RUN apt-get update && apt-get install -y \
    gedit \
    dbus-x11 \
    x11-apps \
    && rm -rf /var/lib/apt/lists/*

# Working directory inside the container
WORKDIR /workspace

# Default command
CMD ["bash"]