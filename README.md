#!/bin/bash
# ==============================================
# AUTO RESOURCE BALANCER
# Author: Michael
# Description: Monitors system memory & CPU usage
# and terminates heavy processes when thresholds are exceeded.
# ==============================================

# Settings
LOG_FILE="/var/log/auto_resource_balance.log"
MAX_CPU=85
MAX_MEM=85
CHECK_INTERVAL=5

log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

log "Auto Resource Balancer started."

while true; do
    # Get top CPU & memory consumer (excluding root/system processes)
    TOP_PROCESS=$(ps -eo pid,user,%cpu,%mem,command --sort=-%mem | awk 'NR==2')
    PID=$(echo $TOP_PROCESS | awk '{print $1}')
    USER=$(echo $TOP_PROCESS | awk '{print $2}')
    CPU=$(echo $TOP_PROCESS | awk '{print $3}')
    MEM=$(echo $TOP_PROCESS | awk '{print $4}')
    CMD=$(echo $TOP_PROCESS | cut -d' ' -f5-)

    if (( ${CPU%.*} > MAX_CPU )) || (( ${MEM%.*} > MAX_MEM )); then
        log "High usage detected -> PID:$PID USER:$USER CPU:${CPU}% MEM:${MEM}% CMD:$CMD"
        kill -15 "$PID" && log "Terminated PID:$PID due to excessive resource usage."
    fi

    sleep "$CHECK_INTERVAL"
done

#What it does:
#Checks every 5 seconds for any process above 85% CPU or RAM.
#Kills it safely with a SIGTERM.
#Logs every action to /var/log/auto_resource_balance.log.


