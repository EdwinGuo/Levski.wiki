[Unit]
Description=service orchestration for internal jobs
After=postgresql.service
Wants=postgresql.service

[Service]
#EnvironmentFile=/etc/sysconfig/airflow
User=user
Group=group
Type=simple
WorkingDirectory=/flask
ExecStart=/bin/python /flask/trigger.py
Restart=on-failure
RestartSec=30s
PrivateTmp=true
# Consider service failed if did not start after 5 minutes
TimeoutStartSec=5m

[Install]

WantedBy=multi-user.target
