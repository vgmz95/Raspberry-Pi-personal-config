# scanservjs does not ship the HP SANE backend (hpaio) required by the Photosmart C3180
FROM sbs20/scanservjs:latest
RUN apt-get update \
 && apt-get install -y --no-install-recommends libsane-hpaio dbus \
 && rm -rf /var/lib/apt/lists/*
# Match the host user (victor, 1000:1000) so scans are not owned by root.
# The scanservjs user is already in the lp group, which owns the scanner USB device.
RUN groupadd -g 1000 scans \
 && usermod -u 1000 -g 1000 scanservjs \
 && mkdir -p /var/lib/snmp \
 && chown -R 1000:1000 /var/lib/scanservjs /var/lib/snmp
# hpaio aborts mid-scan without a system D-Bus. Run a private one in the container
# rather than mounting the host bus. The stale pid file is removed so restarts work.
# Root is only used to start D-Bus; the web app then runs as scanservjs.
ENTRYPOINT ["/bin/sh", "-c", "mkdir -p /run/dbus && rm -f /run/dbus/pid && dbus-daemon --system --fork && export HOME=/var/lib/scanservjs && exec setpriv --reuid=scanservjs --regid=scans --init-groups --inh-caps=-all --no-new-privs /entrypoint.sh"]
