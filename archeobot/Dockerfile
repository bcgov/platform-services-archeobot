FROM registry.redhat.io/openshift4/ose-ansible-rhel9-operator:v4.20

# All of the requirements are included in the base image, as indicated by:
#   ansible-galaxy collection list
#COPY requirements.yaml ${HOME}/requirements.yaml
#RUN ansible-galaxy collection install -r ${HOME}/requirements.yaml \
# && chmod -R ug+rwx ${HOME}/.ansible
RUN chmod -R ug+rwx ${HOME}/.ansible

# That being said, to future-proof the build, make sure the image has what we need
RUN for c in cloud.common kubernetes.core operator_sdk.util; do \
      ansible-galaxy collection list "$c" 2>/dev/null | grep -q "^$c " \
        || { echo "missing collection: $c" >&2; exit 1; }; \
    done

COPY watches.yaml ${HOME}/watches.yaml
COPY roles/ ${HOME}/roles/
COPY playbooks/ ${HOME}/playbooks/
#COPY test/ ${HOME}/test/
