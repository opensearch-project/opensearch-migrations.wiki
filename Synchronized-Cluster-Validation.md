### Assumptions
The Migration Assistant has been deployed with support for replaying captured traffic (see [trafficReplayerServiceEnabled]](Configuration-Options)).



```
root@ip-10-0-2-66:~# console replay status
(<ReplayStatus.STOPPED: 4>, 'Running=0\nPending=0\nDesired=0')
```
```
root@ip-10-0-2-66:~# console replay start
Replayer started successfully.
Service migration-dev-traffic-replayer-default set to 1 desired count. Currently 0 running and 0 pending.
```
```
root@ip-10-0-2-66:~# console replay stop
Replayer stopped successfully.
Service migration-dev-traffic-replayer-default set to 0 desired count. Currently 0 running and 0 pending.
```

### Limitations

### Troubleshooting

### Related Links

### How to Contribute

owner: gregschohn