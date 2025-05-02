This is the openrc version of the start and stop script for alpine.I had wanted to put in a PR, but there seems to be no contrib directory, so I am putting it here. 

```bash
#!/sbin/openrc-run

name="ferron"
description="Ferron web server"
command="/usr/sbin/ferron"
command_args="-c /etc/ferron.yaml"
pidfile="/run/${RC_SVCNAME}.pid"
command_user="ferron"

depend() {
    need localmount net syslog
    use named
}

start_pre() {
    ulimit -n 12000
    setcap 'cap_net_bind_service=+ep' $command
}

start() {
    ebegin "Starting ${name}"
    start-stop-daemon --start --quiet --background \
        --pidfile "$pidfile" \
        --make-pidfile \
        --user "$command_user" \
        --exec "$command" -- $command_args
    eend $?
}

stop() {
    ebegin "Stopping ${name}"
    start-stop-daemon --stop --quiet --pidfile "$pidfile"
    eend $?
}

reload() {
    ebegin "Reloading ${name}"
    start-stop-daemon --signal HUP --quiet --pidfile "$pidfile"
    eend $?
}

status() {
    if [ -f "$pidfile" ]; then
        pid=$(cat "$pidfile")
        if [ -n "$pid" ] && ps -p "$pid" > /dev/null 2>&1; then
            echo "${name} (pid $pid) is running"
            return 0
        fi
    fi
    echo "${name} is stopped"
    return 1
}
```