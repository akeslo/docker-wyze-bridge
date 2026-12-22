FROM ghcr.io/akeslo/docker-wyze-bridge:latest

# The base image runs as wyze (uid 1000; see docker/Dockerfile.multiarch), so this add-on
# inherits an ordinary user. Stated here as well so the add-on image is non-root by its own
# file, even against a cached base, and a file scan sees the USER directive.
USER wyze
