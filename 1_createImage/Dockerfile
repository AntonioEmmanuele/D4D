# Start from ubuntu 22.04 base image FS.
FROM ubuntu:22.04

# Avoids Ubuntu asking for user input during package installation
# It does it by setting an environment variable in the backend.
ENV DEBIAN_FRONTEND=noninteractive

# These commands execute ONLY DURING THE BUILDING PROCESS. They install bash and 
# some applications.
RUN apt-get update && apt-get install -y bash \
    && rm -rf /var/lib/apt/lists/*

# Set default working directory
WORKDIR /workspace

# Open bash when the container starts
CMD ["bash"]