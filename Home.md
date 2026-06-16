postrotate
        /bin/systemctl kill -s HUP fluentd >/dev/null 2>&1 || true
    endscript