FROM jenkins/jenkins:lts-jdk21

# Plugins are baked into the image so the controller is reproducible.
COPY --chown=jenkins:jenkins plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt