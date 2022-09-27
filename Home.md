startup


``` bash
go run cmd/remoteexec_proxy/main.go --port 5050 \
  --remoteexec-addr 127.0.0.1:50051 \
  --remote-instance-name default_instance \
  --insecure-remoteexec \
  --allowed-users "charlselee59@gmail.com" \
  --exec-missing-input-limit 0 \
  --exec-check-missing-timeout 30m \
  --exec-max-retry-count 0
```