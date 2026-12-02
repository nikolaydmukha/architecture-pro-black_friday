## Как запустить

Запускаем инстансы и роутер

```shell
docker compose up -d \
  configsvr1 configsvr2 configsvr3 \
  shard1-1 shard1-2 shard1-3 \
  shard2-1 shard2-2 shard2-3 \
  mongos
```
Проверим, что все 9 подняты
```shell
docker compose ps
```
Инициализируем Config Server Replica Set
```shell
docker compose exec -T configsvr1 mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "configRS",
  configsvr: true,
  members: [
    { _id: 0, host: "configsvr1:27017" },
    { _id: 1, host: "configsvr2:27017" },
    { _id: 2, host: "configsvr3:27017" }
  ]
})
EOF
```
После завершения выборов Primary и смотрим состояние:
```shell
docker compose exec -T configsvr1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
```
Должен быть 1 Primary и 2 Secondary
```shell
docker compose exec -T configsvr1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
configRS [direct: primary] test> {
  set: 'configRS',
  date: ISODate('2026-12-02T19:47:04.744Z'),
  myState: 1,
  term: Long('1'),
  syncSourceHost: '',
  syncSourceId: -1,
  configsvr: true,
  heartbeatIntervalMillis: Long('2000'),
  majorityVoteCount: 2,
  writeMajorityCount: 2,
  votingMembersCount: 3,
  writableVotingMembersCount: 3,
  optimes: {
    lastCommittedOpTime: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
    lastCommittedWallTime: ISODate('2026-12-02T19:47:04.620Z'),
    readConcernMajorityOpTime: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
    appliedOpTime: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
    durableOpTime: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
    writtenOpTime: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
    lastAppliedWallTime: ISODate('2026-12-02T19:47:04.620Z'),
    lastDurableWallTime: ISODate('2026-12-02T19:47:04.620Z'),
    lastWrittenWallTime: ISODate('2026-12-02T19:47:04.620Z')
  },
  lastStableRecoveryTimestamp: Timestamp({ t: 1796240812, i: 1 }),
  electionCandidateMetrics: {
    lastElectionReason: 'electionTimeout',
    lastElectionDate: ISODate('2026-12-02T19:39:04.094Z'),
    electionTerm: Long('1'),
    lastCommittedOpTimeAtElection: { ts: Timestamp({ t: 1796240333, i: 1 }), t: Long('-1') },
    lastSeenWrittenOpTimeAtElection: { ts: Timestamp({ t: 1796240333, i: 1 }), t: Long('-1') },
    lastSeenOpTimeAtElection: { ts: Timestamp({ t: 1796240333, i: 1 }), t: Long('-1') },
    numVotesNeeded: 2,
    priorityAtElection: 1,
    electionTimeoutMillis: Long('10000'),
    numCatchUpOps: Long('0'),
    newTermStartDate: ISODate('2026-12-02T19:39:04.131Z'),
    wMajorityWriteAvailabilityDate: ISODate('2026-12-02T19:39:04.619Z')
  },
  members: [
    {
      _id: 0,
      name: 'configsvr1:27017',
      health: 1,
      state: 1,
      stateStr: 'PRIMARY',
      uptime: 511,
      optime: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:47:04.000Z'),
      optimeWritten: { ts: Timestamp({ t: 1796240824, i: 1 }), t: Long('1') },
      optimeWrittenDate: ISODate('2026-12-02T19:47:04.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240812, i: 1 }),
      syncSourceHost: '',
      syncSourceId: -1,
      infoMessage: '',
      electionTime: Timestamp({ t: 1796240344, i: 1 }),
      electionDate: ISODate('2026-12-02T19:39:04.000Z'),
      configVersion: 1,
      configTerm: 1,
      self: true,
      lastHeartbeatMessage: ''
    },
    {
      _id: 1,
      name: 'configsvr2:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 491,
      optime: { ts: Timestamp({ t: 1796240823, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796240823, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796240823, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:47:03.000Z'),
      optimeDurableDate: ISODate('2026-12-02T19:47:03.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T19:47:03.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240813, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T19:47:04.431Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T19:47:03.500Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'configsvr1:27017',
      syncSourceId: 0,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    },
    {
      _id: 2,
      name: 'configsvr3:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 491,
      optime: { ts: Timestamp({ t: 1796240823, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796240823, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796240823, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:47:03.000Z'),
      optimeDurableDate: ISODate('2026-12-02T19:47:03.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T19:47:03.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:47:04.620Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240814, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T19:47:04.430Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T19:47:03.500Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'configsvr1:27017',
      syncSourceId: 0,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    }
  ],
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796240824, i: 1 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796240824, i: 1 })
}
configRS [direct: primary] test> %  
```
Инициализируем шарды
```shell
docker compose exec -T shard1-1 mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "shard1RS",
  members: [
    { _id: 0, host: "shard1-1:27017" },
    { _id: 1, host: "shard1-2:27017" },
    { _id: 2, host: "shard1-3:27017" }
  ]
})
EOF

docker compose exec -T shard2-1 mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "shard2RS",
  members: [
    { _id: 0, host: "shard2-1:27017" },
    { _id: 1, host: "shard2-2:27017" },
    { _id: 2, host: "shard2-3:27017" }
  ]
})
EOF
```

Можно проверить
```shell
docker compose exec -T shard1-1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF

docker compose exec -T shard2-1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
```
Ожидаем в каждом 1 Primary и 2 Secondary
```shell
docker compose exec -T shard2-1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
shard2RS [direct: primary] test> {
  set: 'shard2RS',
  date: ISODate('2026-12-02T19:49:09.115Z'),
  myState: 1,
  term: Long('1'),
  syncSourceHost: '',
  syncSourceId: -1,
  heartbeatIntervalMillis: Long('2000'),
  majorityVoteCount: 2,
  writeMajorityCount: 2,
  votingMembersCount: 3,
  writableVotingMembersCount: 3,
  optimes: {
    lastCommittedOpTime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
    lastCommittedWallTime: ISODate('2026-12-02T19:49:06.968Z'),
    readConcernMajorityOpTime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
    appliedOpTime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
    durableOpTime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
    writtenOpTime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
    lastAppliedWallTime: ISODate('2026-12-02T19:49:06.968Z'),
    lastDurableWallTime: ISODate('2026-12-02T19:49:06.968Z'),
    lastWrittenWallTime: ISODate('2026-12-02T19:49:06.968Z')
  },
  lastStableRecoveryTimestamp: Timestamp({ t: 1796240916, i: 1 }),
  electionCandidateMetrics: {
    lastElectionReason: 'electionTimeout',
    lastElectionDate: ISODate('2026-12-02T19:39:56.885Z'),
    electionTerm: Long('1'),
    lastCommittedOpTimeAtElection: { ts: Timestamp({ t: 1796240386, i: 1 }), t: Long('-1') },
    lastSeenWrittenOpTimeAtElection: { ts: Timestamp({ t: 1796240386, i: 1 }), t: Long('-1') },
    lastSeenOpTimeAtElection: { ts: Timestamp({ t: 1796240386, i: 1 }), t: Long('-1') },
    numVotesNeeded: 2,
    priorityAtElection: 1,
    electionTimeoutMillis: Long('10000'),
    numCatchUpOps: Long('0'),
    newTermStartDate: ISODate('2026-12-02T19:39:56.917Z'),
    wMajorityWriteAvailabilityDate: ISODate('2026-12-02T19:39:57.406Z')
  },
  members: [
    {
      _id: 0,
      name: 'shard2-1:27017',
      health: 1,
      state: 1,
      stateStr: 'PRIMARY',
      uptime: 635,
      optime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:49:06.000Z'),
      optimeWritten: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeWrittenDate: ISODate('2026-12-02T19:49:06.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240916, i: 1 }),
      syncSourceHost: '',
      syncSourceId: -1,
      infoMessage: '',
      electionTime: Timestamp({ t: 1796240396, i: 1 }),
      electionDate: ISODate('2026-12-02T19:39:56.000Z'),
      configVersion: 1,
      configTerm: 1,
      self: true,
      lastHeartbeatMessage: ''
    },
    {
      _id: 1,
      name: 'shard2-2:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 562,
      optime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:49:06.000Z'),
      optimeDurableDate: ISODate('2026-12-02T19:49:06.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T19:49:06.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240926, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T19:49:07.177Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T19:49:08.084Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'shard2-1:27017',
      syncSourceId: 0,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    },
    {
      _id: 2,
      name: 'shard2-3:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 562,
      optime: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796240946, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:49:06.000Z'),
      optimeDurableDate: ISODate('2026-12-02T19:49:06.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T19:49:06.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:49:06.968Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240926, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T19:49:07.177Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T19:49:08.084Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'shard2-1:27017',
      syncSourceId: 0,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    }
  ],
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796240946, i: 1 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796240946, i: 1 })
}
shard2RS [direct: primary] test> %                                                                                                                                     
nikolaydmukha@MacBook-Air-Nikolay task 3 % docker compose exec -T shard1-1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
shard1RS [direct: primary] test> {
  set: 'shard1RS',
  date: ISODate('2026-12-02T19:49:34.856Z'),
  myState: 1,
  term: Long('1'),
  syncSourceHost: '',
  syncSourceId: -1,
  heartbeatIntervalMillis: Long('2000'),
  majorityVoteCount: 2,
  writeMajorityCount: 2,
  votingMembersCount: 3,
  writableVotingMembersCount: 3,
  optimes: {
    lastCommittedOpTime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
    lastCommittedWallTime: ISODate('2026-12-02T19:49:34.408Z'),
    readConcernMajorityOpTime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
    appliedOpTime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
    durableOpTime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
    writtenOpTime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
    lastAppliedWallTime: ISODate('2026-12-02T19:49:34.408Z'),
    lastDurableWallTime: ISODate('2026-12-02T19:49:34.408Z'),
    lastWrittenWallTime: ISODate('2026-12-02T19:49:34.408Z')
  },
  lastStableRecoveryTimestamp: Timestamp({ t: 1796240954, i: 1 }),
  electionCandidateMetrics: {
    lastElectionReason: 'electionTimeout',
    lastElectionDate: ISODate('2026-12-02T19:39:34.326Z'),
    electionTerm: Long('1'),
    lastCommittedOpTimeAtElection: { ts: Timestamp({ t: 1796240364, i: 1 }), t: Long('-1') },
    lastSeenWrittenOpTimeAtElection: { ts: Timestamp({ t: 1796240364, i: 1 }), t: Long('-1') },
    lastSeenOpTimeAtElection: { ts: Timestamp({ t: 1796240364, i: 1 }), t: Long('-1') },
    numVotesNeeded: 2,
    priorityAtElection: 1,
    electionTimeoutMillis: Long('10000'),
    numCatchUpOps: Long('0'),
    newTermStartDate: ISODate('2026-12-02T19:39:34.354Z'),
    wMajorityWriteAvailabilityDate: ISODate('2026-12-02T19:39:34.850Z')
  },
  members: [
    {
      _id: 0,
      name: 'shard1-1:27017',
      health: 1,
      state: 1,
      stateStr: 'PRIMARY',
      uptime: 661,
      optime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:49:34.000Z'),
      optimeWritten: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeWrittenDate: ISODate('2026-12-02T19:49:34.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240954, i: 1 }),
      syncSourceHost: '',
      syncSourceId: -1,
      infoMessage: '',
      electionTime: Timestamp({ t: 1796240374, i: 1 }),
      electionDate: ISODate('2026-12-02T19:39:34.000Z'),
      configVersion: 1,
      configTerm: 1,
      self: true,
      lastHeartbeatMessage: ''
    },
    {
      _id: 1,
      name: 'shard1-2:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 610,
      optime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:49:34.000Z'),
      optimeDurableDate: ISODate('2026-12-02T19:49:34.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T19:49:34.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240964, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T19:49:34.753Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T19:49:33.735Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'shard1-1:27017',
      syncSourceId: 0,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    },
    {
      _id: 2,
      name: 'shard1-3:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 610,
      optime: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796240974, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T19:49:34.000Z'),
      optimeDurableDate: ISODate('2026-12-02T19:49:34.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T19:49:34.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastDurableWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastWrittenWallTime: ISODate('2026-12-02T19:49:34.408Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796240964, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T19:49:34.753Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T19:49:33.735Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'shard1-1:27017',
      syncSourceId: 0,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    }
  ],
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796240974, i: 1 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796240974, i: 1 })
}
shard1RS [direct: primary] test> %
```
Проверка репликации
```shell
docker compose exec -T shard1-2 mongosh --port 27017 --quiet <<EOF
db.hello()
EOF
```
В результате isWritablePrimary должен быть false, а secondary — true.
Аналогично shard1-3, shard2-2, shard2-3, configsvr2 и configsvr3.

Добавление двух шардов в кластер
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1RS/shard1-1:27017,shard1-2:27017,shard1-3:27017")

sh.addShard("shard2RS/shard2-1:27017,shard2-2:27017,shard2-3:27017")

sh.status()
EOF
```
В выводе должны появиться два шарда:
- shard1RS
- shard2RS
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1RS/shard1-1:27017,shard1-2:27017,shard1-3:27017")

sh.addShard("shard2RS/shard2-1:27017,shard2-2:27017,shard2-3:27017")

sh.status()
EOF
[direct: mongos] test> {
  shardAdded: 'shard1RS',
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796240481, i: 73 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796240481, i: 73 })
}
[direct: mongos] test> 
[direct: mongos] test> {
  shardAdded: 'shard2RS',
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796240481, i: 121 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796240481, i: 121 })
}
[direct: mongos] test> 
[direct: mongos] test> shardingVersion
{
  _id: ObjectId('6b1073d822652baac51b3af9'),
  clusterId: ObjectId('6b1073d822652baac51b3af8')
}
---
shards
[
  {
    _id: 'shard1RS',
    uuid: UUID('3b7d9aa8-29b2-49b9-a0a0-80e564e87a16'),
    host: 'shard1RS/shard1-1:27017,shard1-2:27017,shard1-3:27017',
    topologyTime: Timestamp({ t: 1796240481, i: 44 }),
    replSetConfigVersion: Long('-1')
  },
  {
    _id: 'shard2RS',
    uuid: UUID('34d341f7-c48d-45b6-8102-25dd8a46f848'),
    host: 'shard2RS/shard2-1:27017,shard2-2:27017,shard2-3:27017',
    topologyTime: Timestamp({ t: 1796240481, i: 96 }),
    replSetConfigVersion: Long('-1')
  }
]
---
active mongoses
[ { '9.0.8': 1 } ]
---
autosplit
{ 'Currently enabled': 'yes' }
---
balancer
{
  'Currently enabled': 'yes',
  'Currently running': 'no',
  'Failed balancer rounds in last 5 attempts': 0,
  'Migration Results for the last 24 hours': 'No recent migrations'
}
---
shardedDataDistribution
[]
---
databases
[
  {
    database: { _id: 'config', primary: 'config', partitioned: true },
    collections: {}
  }
]
[direct: mongos] test> %       
```
Создание базы и коллекции
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.enableSharding("somedb")

use somedb

db.helloDoc.createIndex({ _id: "hashed" })

sh.shardCollection(
  "somedb.helloDoc",
  { _id: "hashed" },
  { numInitialChunks: 2 }
)

sh.status()
EOF
```

Наполняем коллекцию скриптом из репы и проверяем количество документов на шардах
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```
![count.png](count.png)

Смотрим распределение
```shell
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.getShardDistribution()
EOF
```
![split.png](split.png)

Запуск приложения
```shell
docker compose up -d pymongo_api
```
![localhost.png](localhost.png)