## Как запустить

Запускаем инстансы и роутер
```shell
docker compose up -d \
  configsvr1 configsvr2 configsvr3 \
  shard1-1 shard1-2 shard1-3 \
  shard2-1 shard2-2 shard2-3
```
Проверяем, что все запущено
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
  date: ISODate('2026-12-02T20:11:33.004Z'),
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
    lastCommittedOpTime: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
    lastCommittedWallTime: ISODate('2026-12-02T20:11:32.314Z'),
    readConcernMajorityOpTime: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
    appliedOpTime: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
    durableOpTime: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
    writtenOpTime: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
    lastAppliedWallTime: ISODate('2026-12-02T20:11:32.314Z'),
    lastDurableWallTime: ISODate('2026-12-02T20:11:32.314Z'),
    lastWrittenWallTime: ISODate('2026-12-02T20:11:32.314Z')
  },
  lastStableRecoveryTimestamp: Timestamp({ t: 1796242249, i: 1 }),
  electionCandidateMetrics: {
    lastElectionReason: 'electionTimeout',
    lastElectionDate: ISODate('2026-12-02T20:11:01.167Z'),
    electionTerm: Long('1'),
    lastCommittedOpTimeAtElection: { ts: Timestamp({ t: 1796242249, i: 1 }), t: Long('-1') },
    lastSeenWrittenOpTimeAtElection: { ts: Timestamp({ t: 1796242249, i: 1 }), t: Long('-1') },
    lastSeenOpTimeAtElection: { ts: Timestamp({ t: 1796242249, i: 1 }), t: Long('-1') },
    numVotesNeeded: 2,
    priorityAtElection: 1,
    electionTimeoutMillis: Long('10000'),
    numCatchUpOps: Long('0'),
    newTermStartDate: ISODate('2026-12-02T20:11:01.192Z'),
    wMajorityWriteAvailabilityDate: ISODate('2026-12-02T20:11:01.685Z')
  },
  members: [
    {
      _id: 0,
      name: 'configsvr1:27017',
      health: 1,
      state: 1,
      stateStr: 'PRIMARY',
      uptime: 118,
      optime: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:11:32.000Z'),
      optimeWritten: { ts: Timestamp({ t: 1796242292, i: 1 }), t: Long('1') },
      optimeWrittenDate: ISODate('2026-12-02T20:11:32.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242249, i: 1 }),
      syncSourceHost: '',
      syncSourceId: -1,
      infoMessage: 'Could not find member to sync from',
      electionTime: Timestamp({ t: 1796242261, i: 1 }),
      electionDate: ISODate('2026-12-02T20:11:01.000Z'),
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
      uptime: 43,
      optime: { ts: Timestamp({ t: 1796242290, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796242290, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796242290, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:11:30.000Z'),
      optimeDurableDate: ISODate('2026-12-02T20:11:30.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T20:11:30.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242249, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T20:11:31.185Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T20:11:32.191Z'),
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
      uptime: 43,
      optime: { ts: Timestamp({ t: 1796242290, i: 1 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796242290, i: 1 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796242290, i: 1 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:11:30.000Z'),
      optimeDurableDate: ISODate('2026-12-02T20:11:30.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T20:11:30.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:11:32.314Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242249, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T20:11:31.185Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T20:11:32.191Z'),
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
    clusterTime: Timestamp({ t: 1796242292, i: 1 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796242292, i: 1 })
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
docker compose exec -T shard1-1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF

docker compose exec -T shard2-1 mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
shard1RS [direct: primary] test> {
  set: 'shard1RS',
  date: ISODate('2026-12-02T20:12:54.243Z'),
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
    lastCommittedOpTime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
    lastCommittedWallTime: ISODate('2026-12-02T20:12:35.329Z'),
    readConcernMajorityOpTime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
    appliedOpTime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
    durableOpTime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
    writtenOpTime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
    lastAppliedWallTime: ISODate('2026-12-02T20:12:35.329Z'),
    lastDurableWallTime: ISODate('2026-12-02T20:12:35.329Z'),
    lastWrittenWallTime: ISODate('2026-12-02T20:12:35.329Z')
  },
  lastStableRecoveryTimestamp: Timestamp({ t: 1796242344, i: 1 }),
  electionCandidateMetrics: {
    lastElectionReason: 'electionTimeout',
    lastElectionDate: ISODate('2026-12-02T20:12:35.257Z'),
    electionTerm: Long('1'),
    lastCommittedOpTimeAtElection: { ts: Timestamp({ t: 1796242344, i: 1 }), t: Long('-1') },
    lastSeenWrittenOpTimeAtElection: { ts: Timestamp({ t: 1796242344, i: 1 }), t: Long('-1') },
    lastSeenOpTimeAtElection: { ts: Timestamp({ t: 1796242344, i: 1 }), t: Long('-1') },
    numVotesNeeded: 2,
    priorityAtElection: 1,
    electionTimeoutMillis: Long('10000'),
    numCatchUpOps: Long('0'),
    newTermStartDate: ISODate('2026-12-02T20:12:35.284Z'),
    wMajorityWriteAvailabilityDate: ISODate('2026-12-02T20:12:35.772Z')
  },
  members: [
    {
      _id: 0,
      name: 'shard1-1:27017',
      health: 1,
      state: 1,
      stateStr: 'PRIMARY',
      uptime: 200,
      optime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:12:35.000Z'),
      optimeWritten: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeWrittenDate: ISODate('2026-12-02T20:12:35.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242344, i: 1 }),
      syncSourceHost: '',
      syncSourceId: -1,
      infoMessage: 'Could not find member to sync from',
      electionTime: Timestamp({ t: 1796242355, i: 1 }),
      electionDate: ISODate('2026-12-02T20:12:35.000Z'),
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
      uptime: 29,
      optime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:12:35.000Z'),
      optimeDurableDate: ISODate('2026-12-02T20:12:35.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T20:12:35.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242344, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T20:12:53.276Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T20:12:52.277Z'),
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
      uptime: 29,
      optime: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796242355, i: 15 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:12:35.000Z'),
      optimeDurableDate: ISODate('2026-12-02T20:12:35.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T20:12:35.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:12:35.329Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242344, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T20:12:53.276Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T20:12:52.271Z'),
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
    clusterTime: Timestamp({ t: 1796242355, i: 15 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796242355, i: 15 })
}
shard1RS [direct: primary] test> shard2RS [direct: secondary] test> {
  set: 'shard2RS',
  date: ISODate('2026-12-02T20:12:54.842Z'),
  myState: 2,
  term: Long('1'),
  syncSourceHost: 'shard2-3:27017',
  syncSourceId: 2,
  heartbeatIntervalMillis: Long('2000'),
  majorityVoteCount: 2,
  writeMajorityCount: 2,
  votingMembersCount: 3,
  writableVotingMembersCount: 3,
  optimes: {
    lastCommittedOpTime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
    lastCommittedWallTime: ISODate('2026-12-02T20:12:36.478Z'),
    readConcernMajorityOpTime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
    appliedOpTime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
    durableOpTime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
    writtenOpTime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
    lastAppliedWallTime: ISODate('2026-12-02T20:12:36.478Z'),
    lastDurableWallTime: ISODate('2026-12-02T20:12:36.478Z'),
    lastWrittenWallTime: ISODate('2026-12-02T20:12:36.478Z')
  },
  lastStableRecoveryTimestamp: Timestamp({ t: 1796242345, i: 1 }),
  electionParticipantMetrics: {
    votedForCandidate: true,
    electionTerm: Long('1'),
    lastVoteDate: ISODate('2026-12-02T20:12:36.405Z'),
    electionCandidateMemberId: 2,
    voteReason: '',
    lastWrittenOpTimeAtElection: { ts: Timestamp({ t: 1796242345, i: 1 }), t: Long('-1') },
    maxWrittenOpTimeInSet: { ts: Timestamp({ t: 1796242345, i: 1 }), t: Long('-1') },
    lastAppliedOpTimeAtElection: { ts: Timestamp({ t: 1796242345, i: 1 }), t: Long('-1') },
    maxAppliedOpTimeInSet: { ts: Timestamp({ t: 1796242345, i: 1 }), t: Long('-1') },
    priorityAtElection: 1,
    newTermStartDate: ISODate('2026-12-02T20:12:36.430Z'),
    newTermAppliedDate: ISODate('2026-12-02T20:12:36.946Z')
  },
  members: [
    {
      _id: 0,
      name: 'shard2-1:27017',
      health: 1,
      state: 2,
      stateStr: 'SECONDARY',
      uptime: 200,
      optime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:12:36.000Z'),
      optimeWritten: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeWrittenDate: ISODate('2026-12-02T20:12:36.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242345, i: 1 }),
      syncSourceHost: 'shard2-3:27017',
      syncSourceId: 2,
      infoMessage: '',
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
      uptime: 29,
      optime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:12:36.000Z'),
      optimeDurableDate: ISODate('2026-12-02T20:12:36.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T20:12:36.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242345, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T20:12:53.432Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T20:12:53.431Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: 'shard2-3:27017',
      syncSourceId: 2,
      infoMessage: '',
      configVersion: 1,
      configTerm: 1
    },
    {
      _id: 2,
      name: 'shard2-3:27017',
      health: 1,
      state: 1,
      stateStr: 'PRIMARY',
      uptime: 29,
      optime: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeDurable: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeWritten: { ts: Timestamp({ t: 1796242356, i: 15 }), t: Long('1') },
      optimeDate: ISODate('2026-12-02T20:12:36.000Z'),
      optimeDurableDate: ISODate('2026-12-02T20:12:36.000Z'),
      optimeWrittenDate: ISODate('2026-12-02T20:12:36.000Z'),
      lastAppliedWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastDurableWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastWrittenWallTime: ISODate('2026-12-02T20:12:36.478Z'),
      lastStableRecoveryTimestamp: Timestamp({ t: 1796242345, i: 1 }),
      lastHeartbeat: ISODate('2026-12-02T20:12:53.431Z'),
      lastHeartbeatRecv: ISODate('2026-12-02T20:12:54.421Z'),
      pingMs: Long('0'),
      lastHeartbeatMessage: '',
      syncSourceHost: '',
      syncSourceId: -1,
      infoMessage: '',
      electionTime: Timestamp({ t: 1796242356, i: 1 }),
      electionDate: ISODate('2026-12-02T20:12:36.000Z'),
      configVersion: 1,
      configTerm: 1
    }
  ],
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796242356, i: 15 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796242356, i: 15 })
}
shard2RS [direct: secondary] test> %         
```

Запускаем mongos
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
    clusterTime: Timestamp({ t: 1796242508, i: 73 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796242508, i: 73 })
}
[direct: mongos] test> 
[direct: mongos] test> {
  shardAdded: 'shard2RS',
  ok: 1,
  '$clusterTime': {
    clusterTime: Timestamp({ t: 1796242508, i: 121 }),
    signature: {
      hash: Binary.createFromBase64('AAAAAAAAAAAAAAAAAAAAAAAAAAA=', 0),
      keyId: Long('0')
    }
  },
  operationTime: Timestamp({ t: 1796242508, i: 121 })
}
[direct: mongos] test> 
[direct: mongos] test> shardingVersion
{
  _id: ObjectId('6b107b55cdf824ea4bdaea49'),
  clusterId: ObjectId('6b107b55cdf824ea4bdaea48')
}
---
shards
[
  {
    _id: 'shard1RS',
    uuid: UUID('2f948fc8-9bee-4149-9649-e217273676a5'),
    host: 'shard1RS/shard1-1:27017,shard1-2:27017,shard1-3:27017',
    topologyTime: Timestamp({ t: 1796242508, i: 44 }),
    replSetConfigVersion: Long('-1')
  },
  {
    _id: 'shard2RS',
    uuid: UUID('79043e0a-9b82-47b9-96d5-ee4626820eff'),
    host: 'shard2RS/shard2-1:27017,shard2-2:27017,shard2-3:27017',
    topologyTime: Timestamp({ t: 1796242508, i: 96 }),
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
![count2.png](../count2.png)

Запускаем Redis
```shell
docker compose up -d redis
```
И смотрим статус(ожидаем PONG)
```shell
docker compose exec redis redis-cli ping
```
Запускаем приложение
```shell
docker compose up -d --build pymongo_api
```

Делаем
```shell
curl -s -w "\nВремя: %{time_total} сек.\n" \
  -o /dev/null \
  http://localhost:8080/helloDoc/users
```
![img.png](img.png)

Делаем
```shell
for i in 1 2 3 4 5; do
  curl -s -w "\nЗапрос $i: %{time_total} сек.\n" \
    -o /dev/null \
    http://localhost:8080/helloDoc/users
done
```
![second call.png](../second%20call.png)