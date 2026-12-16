---
id: qaas.userinterfaces.runner.configurationsections.sessions.configurations.tableview
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-22
applies_to: [runner]
keywords: [qaas, userinterfaces, runner, configurationsections, sessions, configurations]
summary: "Sessions Configurations Table View"
---

<!-- Verified-against: QaaS.PackageMirror\schemas\runner-family\latest\docs-manifest.json -->
<!-- Verified-against: QaaS.PackageMirror\schemas\runner-family\latest\schema.json -->

# Sessions Configurations Table View

> TL;DR — Use this generated field table to check property paths, types, required status, defaults, and descriptions.

## When to use {: #when-to-use}

Use this page when you need the exact field path or value type for a configuration section before editing YAML.

## YAML configuration {: #yaml-configuration}

The table below mirrors the schema used by the YAML scaffold page. Nested rows use dotted paths and `[]` for list items.

| Property Path | Type | Required | Default | Description |
| ------------- | ---- | -------- | ------- | ----------- |
| `Sessions` | `list or string or null` | &#10006 |  | List of all sessions to run. Sessions contain the actions performed against the tested system and its underlying infrastructure in order to receive response data from the tested system to assert on. |
| `Sessions[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Name` | `string` | &#10004 |  | The name of the session, used to uniquely identify it and its output |
| `Sessions[].Category` | `string or null` | &#10006 |  | The category of the session, you can filter which categories to run using the -I flag |
| `Sessions[].RunUntilStage` | `integer or string or null` | &#10006 |  | Optional stage number that decides when the runner waits for this session to complete. If omitted, the session becomes visible only after its own stage completes. If set, the runner defers waiting until the configured future stage is reached. |
| `Sessions[].SaveData` | `string or true/false` | &#10006 | True | Whether or not to save the session's output, if false any data is discarded after its iterated over and the SessionData as a whole is not saved. |
| `Sessions[].Stage` | `integer or string or null` | &#10006 |  | The stage of the session. Sessions with the same stage runs together. stage defaultly gets the index of the session in session list  |
| `Sessions[].TimeZoneId` | `string` | &#10006 | Asia/Jerusalem | The time zone id used when offset-based date conversions need daylight-saving rules. Defaults to Asia/Jerusalem. |
| `Sessions[].TimeoutAfterSessionMs` | `integer or string` | &#10006 | 0 | The time in milliseconds to wait after the session ends |
| `Sessions[].TimeoutBeforeSessionMs` | `integer or string` | &#10006 | 0 | The time in milliseconds to wait before the session starts |
| `Sessions[].Collectors` | `list or string or null` | &#10006 |  | List of all collectors to build and run for this session. Collectors fetch information about the application from 3rd party apis on the sessions runtime |
| `Sessions[].Collectors[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Collectors[].Name` | `string` | &#10004 |  | The name of the collector |
| `Sessions[].Collectors[].EndTimeReachedCheckIntervalMs` | `integer or string` | &#10006 | 1000 | The check interval in milliseconds of the check that the current UTC time is past the collection end time, so the collection action can happen. |
| `Sessions[].Collectors[].CollectionRange` | `object or string` | &#10006 |  | The collection range of the collector's action contains parameters for the start and end times of the collection range in relation to the start and end time of the collector's session. |
| `Sessions[].Collectors[].CollectionRange.EndTimeMs` | `integer or string` | &#10006 | 0 | The end time of the collection range in relation to the session end time, given in milliseconds, is added to the session's start time as is to determine the collection end time. |
| `Sessions[].Collectors[].CollectionRange.StartTimeMs` | `integer or string` | &#10006 | 0 | The start time of the collection range in relation to the session start time, given in milliseconds, is added to the session's start time as is to determine the collection start time. |
| `Sessions[].Collectors[].DataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned collected data |
| `Sessions[].Collectors[].DataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].Collectors[].DataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].Collectors[].DataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].Collectors[].Prometheus` | `object or string` | &#10006 |  | Collects messages from the prometheus `query_range` API and saves each of them as an item of a vector result's array. vector is a result type in prometheus that represents a set of time series data, every item of its result array represents a single value at a certain time. |
| `Sessions[].Collectors[].Prometheus.Expression` | `string` | &#10004 |  | The expression to query the prometheus query_range API with to collect data |
| `Sessions[].Collectors[].Prometheus.Url` | `string` | &#10004 |  | The prometheus' url, the base url without any route |
| `Sessions[].Collectors[].Prometheus.ApiKey` | `string or null` | &#10006 |  | The api key for interacting with prometheus |
| `Sessions[].Collectors[].Prometheus.SampleIntervalMs` | `integer or string` | &#10006 | 30000 | The interval to sample the expression's value from the prometheus during the collection time range in milliseconds |
| `Sessions[].Collectors[].Prometheus.TimeoutMs` | `integer or string` | &#10006 | 120000 | The timeout in milliseconds for the execution of the query sent to the prometheus API |
| `Sessions[].Consumers` | `list or string or null` | &#10006 |  | List of all consumers to build and run for this session. Consumers use protocols to receive data from the application |
| `Sessions[].Consumers[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Consumers[].Name` | `string` | &#10004 |  | The name of the consumer |
| `Sessions[].Consumers[].TimeoutMs` | `integer or string` | &#10004 |  | The consumption timeout in milliseconds (timeout is the time since last message was read by the consumer) |
| `Sessions[].Consumers[].InitialTimeoutMs` | `integer or string or null` | &#10006 |  | The initial consumption timeout in milliseconds (timeout is the time before any message has been read by the consumer) |
| `Sessions[].Consumers[].Stage` | `integer or string` | &#10006 | 0 | The stage in which the Consumer runs at |
| `Sessions[].Consumers[].Policies` | `list or string` | &#10006 |  | List of policies to use when communicating with this action's protocol |
| `Sessions[].Consumers[].Policies[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance` | `object or string` | &#10006 |  | This policy executes actions in separate stages, each stage has a rate in which to execute the actions included in it and a count or timeout to know after how many actions or after how much time to end the stage and move to the next. |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance.Stages` | `list or string or null` | &#10006 |  | The stages of publishing information, in each stage the messages will be publishedwith a given rate untill 'Amount' messages are generated or untill 'TimeoutMs' is reached |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance.Stages[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance.Stages[].Rate` | `number or string` | &#10004 |  | The amount of actions to perform every `TimeIntervalMs` milliseconds |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance.Stages[].Amount` | `integer or string or null` | &#10006 |  | The number of times to perform action |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance.Stages[].TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Consumers[].Policies[].AdvancedLoadBalance.Stages[].TimeoutMs` | `integer or string or null` | &#10006 |  | The time in milliseconds before stopping the communication action |
| `Sessions[].Consumers[].Policies[].Count` | `object or string` | &#10006 |  |  |
| `Sessions[].Consumers[].Policies[].Count.Count` | `integer or string` | &#10006 |  |  |
| `Sessions[].Consumers[].Policies[].IncreasingLoadBalance` | `object or string` | &#10006 |  | This policy is in charge of controlling the rate in which the action is repeatedly executed and increasing it overtime |
| `Sessions[].Consumers[].Policies[].IncreasingLoadBalance.MaxRate` | `integer or string` | &#10004 |  | The maximum amount of actions to perform every TimeIntervalMs milliseconds |
| `Sessions[].Consumers[].Policies[].IncreasingLoadBalance.StartRate` | `integer or string` | &#10004 |  | The initial amount of actions to perform every TimeIntervalMs milliseconds |
| `Sessions[].Consumers[].Policies[].IncreasingLoadBalance.RateIncrease` | `integer or string or null` | &#10006 | 1 | How much to increase the rate every RateIncreaseIntervalMs |
| `Sessions[].Consumers[].Policies[].IncreasingLoadBalance.RateIncreaseIntervalMs` | `number or string` | &#10006 | 1000 | How often to increase the rate by RateIncrease in milliseconds |
| `Sessions[].Consumers[].Policies[].IncreasingLoadBalance.TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Consumers[].Policies[].LoadBalance` | `object or string` | &#10006 |  | This policy is in charge of controlling the rate in which the action is repeatedly executed |
| `Sessions[].Consumers[].Policies[].LoadBalance.Rate` | `number or string` | &#10004 |  | The amount of actions to perform every `TimeIntervalMs` milliseconds |
| `Sessions[].Consumers[].Policies[].LoadBalance.TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Consumers[].Policies[].Timeout` | `object or string` | &#10006 |  |  |
| `Sessions[].Consumers[].Policies[].Timeout.TimeoutMs` | `integer or string` | &#10006 |  |  |
| `Sessions[].Consumers[].DataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned consumed data |
| `Sessions[].Consumers[].DataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].Consumers[].DataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].Consumers[].DataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].Consumers[].Deserialize` | `object or string` | &#10006 |  | Serializer to use to deserialize the consumed data |
| `Sessions[].Consumers[].Deserialize.Deserializer` | `one of [Binary / Json / MessagePack / Xml / Yaml / ProtobufMessage / XmlElement]` | &#10006 |  | The deserializer type to use for deserializing. Null means no deserialization will happen. Options are all available `QaaS.Framework.Serialization` deserializers |
| `Sessions[].Consumers[].Deserialize.SpecificType` | `object or string` | &#10006 |  | Configuration for making deserializer deserialize into a specific C# object, if set to null will deserialize to default deserilizer's C# object |
| `Sessions[].Consumers[].Deserialize.SpecificType.TypeFullName` | `string` | &#10004 |  | The full name (including path) of the type |
| `Sessions[].Consumers[].Deserialize.SpecificType.AssemblyName` | `string or null` | &#10006 |  | The name of the assembly the type is located in, If no value is given by default tries to take the entry assembly |
| `Sessions[].Consumers[].ElasticIndices` | `object or string` | &#10006 |  | Consumes documents from elasticsearch indices by an index pattern |
| `Sessions[].Consumers[].ElasticIndices.IndexPattern` | `string` | &#10004 |  | The index pattern of the relevant indices |
| `Sessions[].Consumers[].ElasticIndices.Password` | `string` | &#10004 |  | The password of the elasticsearch |
| `Sessions[].Consumers[].ElasticIndices.Url` | `string` | &#10004 |  | The url of the elasticsearch |
| `Sessions[].Consumers[].ElasticIndices.Username` | `string` | &#10004 |  | The username of the elasticsearch |
| `Sessions[].Consumers[].ElasticIndices.FilterSecondsBeforeRunStartTime` | `integer or string` | &#10006 | 0 | If the ReadFromRunStartTime is enabled, this property specifies how far before the start of the read action to start consuming messages in seconds |
| `Sessions[].Consumers[].ElasticIndices.MatchQueryString` | `string` | &#10006 | * | The match query string for the documents from the relevant indices |
| `Sessions[].Consumers[].ElasticIndices.ReadBatchSize` | `integer or string` | &#10006 | 1000 | The size of the batch of documents to read from the elastic index pattern while scrolling its contents |
| `Sessions[].Consumers[].ElasticIndices.ReadFromRunStartTime` | `string or true/false` | &#10006 | False | Whether to only read messages that arrived to the elastic after the start of the read action (true) or read all messages regardless of arrival time (false) |
| `Sessions[].Consumers[].ElasticIndices.RequestTimeoutMs` | `integer or string` | &#10006 | 30000 | The timeout in milliseconds on the requests sent to the elastic |
| `Sessions[].Consumers[].ElasticIndices.ScrollContextExpirationMs` | `integer or string` | &#10006 | 100000 | Specify how long a consistent view of the index should be maintained for scrolled search in milliseconds |
| `Sessions[].Consumers[].ElasticIndices.TimestampField` | `string` | &#10006 | @timestamp | The json path to the main timestamp field to use for deciding a queried item's latest update time |
| `Sessions[].Consumers[].IbmMqQueue` | `object or string` | &#10006 |  | Consumes messages from IbmMq queue |
| `Sessions[].Consumers[].IbmMqQueue.Channel` | `string` | &#10004 |  | The name of the channel to connect to |
| `Sessions[].Consumers[].IbmMqQueue.HostName` | `string` | &#10004 |  | The name of the host machine hosting the IbmMq |
| `Sessions[].Consumers[].IbmMqQueue.Manager` | `string` | &#10004 |  | The name of the IbmMq manager to connect to |
| `Sessions[].Consumers[].IbmMqQueue.Port` | `integer or string` | &#10004 |  | The port number the IbmMq is listening on |
| `Sessions[].Consumers[].IbmMqQueue.QueueName` | `string` | &#10004 |  | Name of the queue to read messages from |
| `Sessions[].Consumers[].IbmMqQueue.Password` | `string or null` | &#10006 |  | Optional MQCSP password. Configure transport encryption on the MQ channel when sending credentials. |
| `Sessions[].Consumers[].IbmMqQueue.SslCipherSpec` | `string or null` | &#10006 |  | Optional IBM MQ TLS CipherSpec. When omitted, no CipherSpec is configured; choose a value supported by the MQ client, operating system and channel. |
| `Sessions[].Consumers[].IbmMqQueue.SslKeyRepository` | `string or null` | &#10006 |  | Optional IBM MQ certificate store/key repository, such as &#42;USER or &#42;SYSTEM on Windows. Store setup and supported paths depend on the client platform. |
| `Sessions[].Consumers[].IbmMqQueue.SslPeerName` | `string or null` | &#10006 |  | Optional distinguished-name pattern expected in the MQ server certificate. |
| `Sessions[].Consumers[].IbmMqQueue.Username` | `string or null` | &#10006 |  | Optional MQCSP user name. When omitted, the channel determines the connection identity. Supply secrets through configuration overrides rather than committing them. |
| `Sessions[].Consumers[].KafkaTopic` | `object or string` | &#10006 |  | Consumes messages from a kafka topic |
| `Sessions[].Consumers[].KafkaTopic.GroupId` | `string` | &#10004 |  | The group name to be used when reading messages |
| `Sessions[].Consumers[].KafkaTopic.Password` | `string` | &#10004 |  | Kafka Service with read permissions for the topic's password |
| `Sessions[].Consumers[].KafkaTopic.TopicName` | `string` | &#10004 |  | Name of the topic to read messages from |
| `Sessions[].Consumers[].KafkaTopic.Username` | `string` | &#10004 |  | Kafka Service with read permissions for the topic's username |
| `Sessions[].Consumers[].KafkaTopic.AutoOffsetReset` | `one of [Latest / Earliest / Error]` | &#10006 |  | Where the reader starts reading from in the topic when being created, latest means it starts reading only messages received after it started reading, other options such as Earliest can be found online. |
| `Sessions[].Consumers[].KafkaTopic.CommitBatchSize` | `integer or string` | &#10006 | 1000 | Maximum received records between commits in Batched mode. No background timer is used. |
| `Sessions[].Consumers[].KafkaTopic.CommitMode` | `one of [PerMessage / Batched]` | &#10006 |  | Offset persistence mode. PerMessage synchronously commits each received record, including when EnableAutoCommit=false. Batched disables native auto commit/store and commits received offsets at the batch limit, idle read, disconnect or revocation. It does not acknowledge downstream processing; uncommitted receipts can replay after a crash. |
| `Sessions[].Consumers[].KafkaTopic.EnableAutoCommit` | `string or true/false` | &#10006 | True | Whether the read mechanism will commit the offsets automatically and periodically in the background. |
| `Sessions[].Consumers[].KafkaTopic.FetchMinBytes` | `integer or string` | &#10006 | 1 | Minimum number of bytes the broker responds with. If `FetchWaitMaxMs` expires the accumulated data will be sent to the client regardless of this setting. |
| `Sessions[].Consumers[].KafkaTopic.FetchWaitMaxMs` | `integer or string` | &#10006 | 2000 | Maximum time the broker may wait to fill the Fetch response with `FetchMinBytes` of messages. |
| `Sessions[].Consumers[].KafkaTopic.HeartbeatIntervalMs` | `integer or string` | &#10006 | 1000 | Group session keepalive heartbeat interval |
| `Sessions[].Consumers[].KafkaTopic.MaxPollIntervalMs` | `integer or string` | &#10006 | 15000 | Maximum allowed time between calls to read messages for high-level readers. If this interval is exceeded the reader is considered failed and the group will rebalance in order to reassign the partitions to another reader group member |
| `Sessions[].Consumers[].KafkaTopic.MessageMaxBytes` | `integer or string` | &#10006 | 1000000 | Maximum allowed Kafka message size in bytes. Must not exceed broker/topic limits. |
| `Sessions[].Consumers[].KafkaTopic.PartitionAssignmentStrategy` | `one of [Range / RoundRobin / CooperativeSticky]` | &#10006 |  | The name of a partition assignment strategy to use. The elected group leader will use a strategy supported by all members of the group to assign partitions to group members. Options: [ `CooperativeSticky` - Ensures that a reader retains its exsting partitions unless it fails, providing stability in partition ownership` / `Range` - Distributes partitions evenly across readers by assigning each reader a range of partitions / `RoundRobin` - Assigns partitions to readers in a circular order, distributing them sequentially ]  |
| `Sessions[].Consumers[].KafkaTopic.SaslMechanism` | `one of [Gssapi / Plain / ScramSha256 / ScramSha512 / OAuthBearer]` | &#10006 |  | The Sasl mechanism used in the kafka |
| `Sessions[].Consumers[].KafkaTopic.SecurityProtocol` | `one of [Plaintext / Ssl / SaslPlaintext / SaslSsl]` | &#10006 |  | The Sasl's security protocol |
| `Sessions[].Consumers[].KafkaTopic.SessionTimeOutMs` | `integer or string` | &#10006 | 9000 | The maximum amount of time in milliseconds the reader can go without sending a heartbeat to the reader group coordinator before its considered dead |
| `Sessions[].Consumers[].KafkaTopic.HostNames` | `list or string` | &#10004 |  | List of the kafka hostnames (each hostname should contain the port too for example: - 'host1:8080' |
| `Sessions[].Consumers[].KafkaTopic.HostNames[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].MsSqlTable` | `object or string` | &#10006 |  | Consume messages from an mssql database table |
| `Sessions[].Consumers[].MsSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Consumers[].MsSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Consumers[].MsSqlTable.AllowNoInsertionTimeField` | `string or true/false` | &#10006 | False | Set to true to acknowledge that the table has no insertion time column and suppress the related startup warning. |
| `Sessions[].Consumers[].MsSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Consumers[].MsSqlTable.FilterSecondsBeforeRunStartTime` | `integer or string` | &#10006 | 0 | If the ReadFromRunStartTime is enabled, this property specifies how far before the start of the read action to start reading messages in seconds |
| `Sessions[].Consumers[].MsSqlTable.InsertionTimeField` | `string or null` | &#10006 |  | The insertion time field name, in cases where the table can be updated this will be the update time field |
| `Sessions[].Consumers[].MsSqlTable.InsertionTimeTimeZoneOffsetSummerTime` | `integer or string` | &#10006 | 0 | The time zone hour difference in comparison to UTC at summer time (daylight saving time) of the insertion time field |
| `Sessions[].Consumers[].MsSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Consumers[].MsSqlTable.ReadFromRunStartTime` | `string or true/false` | &#10006 | False | Whether to only read messages that arrived to the database after the start of the read action (true) or read all messages regardless of arrival time (false) |
| `Sessions[].Consumers[].MsSqlTable.StreamResults` | `string or true/false` | &#10006 | False | When true, rows are acquired during result enumeration. Dispose the enumerator before Disconnect. Errors can occur after earlier rows and repeat enumeration reruns the query. When false, ReadChunk materializes results before returning. Runner retains results according to its data settings. |
| `Sessions[].Consumers[].MsSqlTable.WhereStatement` | `string or null` | &#10006 |  | The where statement (without the where keyword) to add to the sql query to filter db query results, if no statement is given doesn't use where in the query |
| `Sessions[].Consumers[].MsSqlTable.ColumnsToIgnore` | `list or string` | &#10006 | [] | The columns to ignore in the sql query results, if no columns are given doesn't ignore any columns |
| `Sessions[].Consumers[].MsSqlTable.ColumnsToIgnore[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].MsSqlTable.ColumnsToRead` | `list or string or null` | &#10006 |  | Optional column names to select on the server. Names are quoted as identifiers, not SQL expressions. The insertion-time column is included automatically for timestamps. Null selects all columns; ColumnsToIgnore remains a client-side filter. |
| `Sessions[].Consumers[].MsSqlTable.ColumnsToRead[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].OracleSqlTable` | `object or string` | &#10006 |  | Consume messages from an oracle sql database table |
| `Sessions[].Consumers[].OracleSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Consumers[].OracleSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Consumers[].OracleSqlTable.AllowNoInsertionTimeField` | `string or true/false` | &#10006 | False | Set to true to acknowledge that the table has no insertion time column and suppress the related startup warning. |
| `Sessions[].Consumers[].OracleSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Consumers[].OracleSqlTable.FilterSecondsBeforeRunStartTime` | `integer or string` | &#10006 | 0 | If the ReadFromRunStartTime is enabled, this property specifies how far before the start of the read action to start reading messages in seconds |
| `Sessions[].Consumers[].OracleSqlTable.InsertionTimeField` | `string or null` | &#10006 |  | The insertion time field name, in cases where the table can be updated this will be the update time field |
| `Sessions[].Consumers[].OracleSqlTable.InsertionTimeTimeZoneOffsetSummerTime` | `integer or string` | &#10006 | 0 | The time zone hour difference in comparison to UTC at summer time (daylight saving time) of the insertion time field |
| `Sessions[].Consumers[].OracleSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Consumers[].OracleSqlTable.ReadFromRunStartTime` | `string or true/false` | &#10006 | False | Whether to only read messages that arrived to the database after the start of the read action (true) or read all messages regardless of arrival time (false) |
| `Sessions[].Consumers[].OracleSqlTable.StreamResults` | `string or true/false` | &#10006 | False | When true, rows are acquired during result enumeration. Dispose the enumerator before Disconnect. Errors can occur after earlier rows and repeat enumeration reruns the query. When false, ReadChunk materializes results before returning. Runner retains results according to its data settings. |
| `Sessions[].Consumers[].OracleSqlTable.WhereStatement` | `string or null` | &#10006 |  | The where statement (without the where keyword) to add to the sql query to filter db query results, if no statement is given doesn't use where in the query |
| `Sessions[].Consumers[].OracleSqlTable.ColumnsToIgnore` | `list or string` | &#10006 | [] | The columns to ignore in the sql query results, if no columns are given doesn't ignore any columns |
| `Sessions[].Consumers[].OracleSqlTable.ColumnsToIgnore[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].OracleSqlTable.ColumnsToRead` | `list or string or null` | &#10006 |  | Optional column names to select on the server. Names are quoted as identifiers, not SQL expressions. The insertion-time column is included automatically for timestamps. Null selects all columns; ColumnsToIgnore remains a client-side filter. |
| `Sessions[].Consumers[].OracleSqlTable.ColumnsToRead[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].PostgreSqlTable` | `object or string` | &#10006 |  | Consume messages from an postgresql database table |
| `Sessions[].Consumers[].PostgreSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Consumers[].PostgreSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Consumers[].PostgreSqlTable.AllowNoInsertionTimeField` | `string or true/false` | &#10006 | False | Set to true to acknowledge that the table has no insertion time column and suppress the related startup warning. |
| `Sessions[].Consumers[].PostgreSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Consumers[].PostgreSqlTable.FilterSecondsBeforeRunStartTime` | `integer or string` | &#10006 | 0 | If the ReadFromRunStartTime is enabled, this property specifies how far before the start of the read action to start reading messages in seconds |
| `Sessions[].Consumers[].PostgreSqlTable.InsertionTimeField` | `string or null` | &#10006 |  | The insertion time field name, in cases where the table can be updated this will be the update time field |
| `Sessions[].Consumers[].PostgreSqlTable.InsertionTimeTimeZoneOffsetSummerTime` | `integer or string` | &#10006 | 0 | The time zone hour difference in comparison to UTC at summer time (daylight saving time) of the insertion time field |
| `Sessions[].Consumers[].PostgreSqlTable.IsInsertionTimeFieldTimeZoneTz` | `string or true/false` | &#10006 | False | Whether the InsertionTimeField is of type `timezonetz` (true) or not (false), if it is and this is configurd to true it will be treated as if its timezone is utc |
| `Sessions[].Consumers[].PostgreSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Consumers[].PostgreSqlTable.ReadFromRunStartTime` | `string or true/false` | &#10006 | False | Whether to only read messages that arrived to the database after the start of the read action (true) or read all messages regardless of arrival time (false) |
| `Sessions[].Consumers[].PostgreSqlTable.StreamResults` | `string or true/false` | &#10006 | False | When true, rows are acquired during result enumeration. Dispose the enumerator before Disconnect. Errors can occur after earlier rows and repeat enumeration reruns the query. When false, ReadChunk materializes results before returning. Runner retains results according to its data settings. |
| `Sessions[].Consumers[].PostgreSqlTable.WhereStatement` | `string or null` | &#10006 |  | The where statement (without the where keyword) to add to the sql query to filter db query results, if no statement is given doesn't use where in the query |
| `Sessions[].Consumers[].PostgreSqlTable.ColumnsToIgnore` | `list or string` | &#10006 | [] | The columns to ignore in the sql query results, if no columns are given doesn't ignore any columns |
| `Sessions[].Consumers[].PostgreSqlTable.ColumnsToIgnore[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].PostgreSqlTable.ColumnsToRead` | `list or string or null` | &#10006 |  | Optional column names to select on the server. Names are quoted as identifiers, not SQL expressions. The insertion-time column is included automatically for timestamps. Null selects all columns; ColumnsToIgnore remains a client-side filter. |
| `Sessions[].Consumers[].PostgreSqlTable.ColumnsToRead[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].RabbitMq` | `object or string` | &#10006 |  | Consumes messages from a rabbitmq |
| `Sessions[].Consumers[].RabbitMq.Host` | `string` | &#10004 |  | Rabbitmq hostname |
| `Sessions[].Consumers[].RabbitMq.Arguments` | `object or string or null` | &#10006 |  | Custom queue declaration arguments / x-arguments (e.g. x-message-ttl, x-dead-letter-exchange, x-max-length, etc.) |
| `Sessions[].Consumers[].RabbitMq.AutoDelete` | `string or true/false` | &#10006 | False | Whether the queue is auto-deleted when all consumers unsubscribe |
| `Sessions[].Consumers[].RabbitMq.ContinuationTimeoutSeconds` | `integer or string` | &#10006 | 5 | Amount of time protocol operations (e.g. queue.declare) are allowed to take before timing out in seconds |
| `Sessions[].Consumers[].RabbitMq.CreatedQueueTimeToExpireMs` | `number or string` | &#10006 | 300000 | The amount of milliseconds before the created queue is deleted when it has no readrs |
| `Sessions[].Consumers[].RabbitMq.Durable` | `string or true/false` | &#10006 | False | Whether the queue is durable (survives broker restart) |
| `Sessions[].Consumers[].RabbitMq.ExchangeName` | `string or null` | &#10006 |  | Name of the exchange to read messages fromCannot be set if configured QueueName to read from. |
| `Sessions[].Consumers[].RabbitMq.Exclusive` | `string or true/false` | &#10006 | False | Whether the queue is exclusive (used by only one connection and deleted when connection closes) |
| `Sessions[].Consumers[].RabbitMq.HandshakeContinuationTimeoutSeconds` | `integer or string` | &#10006 | 10 | Amount of time protocol handshake operations are allowed to take before timing out in seconds |
| `Sessions[].Consumers[].RabbitMq.Password` | `string` | &#10006 | admin | Rabbitmq password |
| `Sessions[].Consumers[].RabbitMq.Port` | `integer or string` | &#10006 | 5672 | Rabbitmq Amqp port |
| `Sessions[].Consumers[].RabbitMq.PrefetchCount` | `integer or string` | &#10006 | 100 | Maximum unacknowledged deliveries and buffered messages in subscription mode. Bounds count, not bytes. |
| `Sessions[].Consumers[].RabbitMq.QueueName` | `string or null` | &#10006 |  | Name of the queue to read messages fromCannot be set if configured ExchangeName to read from. |
| `Sessions[].Consumers[].RabbitMq.RequestedConnectionTimeoutSeconds` | `integer or string` | &#10006 | 5 | Timeout setting for connection attempts in seconds |
| `Sessions[].Consumers[].RabbitMq.RoutingKey` | `string` | &#10006 | / | Routing key of messages to read |
| `Sessions[].Consumers[].RabbitMq.UseSubscription` | `string or true/false` | &#10006 | False | Use a bounded push subscription instead of BasicGet polling. Messages are acknowledged when Read receives them, not after downstream processing. Unread buffered deliveries are requeued on disconnect. False uses polling. |
| `Sessions[].Consumers[].RabbitMq.Username` | `string` | &#10006 | admin | Rabbitmq username |
| `Sessions[].Consumers[].RabbitMq.ValidateTopologyOnEveryOperation` | `string or true/false` | &#10006 | True | Check the named exchange before each send and the queue before each polling read. Set false to validate during Connect only. Subscription reads validate the queue during Connect. Queue/exchange deletion is reported by the operation that detects it. |
| `Sessions[].Consumers[].RabbitMq.VirtualHost` | `string` | &#10006 | / | Rabbitmq virual host to access during this connection |
| `Sessions[].Consumers[].S3Bucket` | `object or string` | &#10006 |  | Consumes messages from an s3 bucket |
| `Sessions[].Consumers[].S3Bucket.AccessKey` | `string` | &#10004 |  | S3 account access key |
| `Sessions[].Consumers[].S3Bucket.SecretKey` | `string` | &#10004 |  | S3 account secret access key |
| `Sessions[].Consumers[].S3Bucket.ServiceURL` | `string` | &#10004 |  | S3 service url |
| `Sessions[].Consumers[].S3Bucket.StorageBucket` | `string` | &#10004 |  | Name of S3 bucket |
| `Sessions[].Consumers[].S3Bucket.Delimiter` | `string` | &#10006 |  | Optional S3 key delimiter used with `Prefix` to browse one hierarchy level. S3 returns objects whose remaining key after `Prefix` does not contain the delimiter and rolls deeper keys into common prefixes, which are not consumed as objects. For example, `Prefix: events/` with `Delimiter: /` reads objects directly under `events/`, but not objects under `events/archive/`. Leave empty to read every object matching the prefix, including objects at deeper levels. A delimiter selects a hierarchy level; use `Prefix` to select a path. |
| `Sessions[].Consumers[].S3Bucket.ForcePathStyle` | `string or true/false` | &#10006 | True | When true, requests will always use path style addressing |
| `Sessions[].Consumers[].S3Bucket.MaxConcurrentDownloads` | `integer or string` | &#10006 | 1 | Maximum concurrent S3 body downloads. Defaults to sequential reads. Larger values buffer up to this many objects before yielding them in timestamp order; this limits object count, not total bytes or retained session data. |
| `Sessions[].Consumers[].S3Bucket.MaximumRetryCount` | `integer or string or null` | &#10006 |  | The maximum number of times to retry when an action against the S3 fails due to maximum S3 supported IOPS, if no value is given will retry indefinitely |
| `Sessions[].Consumers[].S3Bucket.Prefix` | `string` | &#10006 |  | Prefix of the objects to read from s3 bucket |
| `Sessions[].Consumers[].S3Bucket.ReadFromRunStartTime` | `string or true/false` | &#10006 | False | Whether to only read messages that were last modified after the start of the read action (true) or read all messages regardless of latest modification time (false) |
| `Sessions[].Consumers[].S3Bucket.ReadStorageHeaders` | `string or true/false` | &#10006 | False | Whether to read S3 user-defined metadata for each consumed object into `MetaData.Storage.Headers`, where assertions can access it. Enabling this performs one additional S3 metadata request per object; leave false to avoid those requests. |
| `Sessions[].Consumers[].S3Bucket.SkipEmptyObjects` | `string or true/false` | &#10006 | False | Whether to skip the read of empty s3 objects or not, if true skips them if false doesnt skip them |
| `Sessions[].Consumers[].S3Bucket.StreamResults` | `string or true/false` | &#10006 | False | When true, download ordered bounded windows as the result is enumerated. Errors may occur after earlier items have been returned and another enumeration downloads again. When false, ReadChunk downloads and materializes repeatable results before returning. Runner retains results according to its data settings. |
| `Sessions[].Consumers[].Socket` | `object or string` | &#10006 |  | Consumes messages from socket communications in various protocols |
| `Sessions[].Consumers[].Socket.Host` | `string` | &#10004 |  | Socket connection endpoint hostname |
| `Sessions[].Consumers[].Socket.Port` | `integer or string` | &#10004 |  | Socket connection endpoint port |
| `Sessions[].Consumers[].Socket.ProtocolType` | `one of [IP / IPv6HopByHopOptions / Unspecified / Icmp / Igmp / Ggp / IPv4 / Tcp / Pup / Udp / Idp / IPv6 / IPv6RoutingHeader / IPv6FragmentHeader / IPSecEncapsulatingSecurityPayload / IPSecAuthenticationHeader / IcmpV6 / IPv6NoNextHeader / IPv6DestinationOptions / ND / Raw / Ipx / Spx / SpxII / Unknown]` | &#10004 |  | Specifies the protocol to use in the socket |
| `Sessions[].Consumers[].Socket.AddressFamily` | `one of [Unspecified / Unix / InterNetwork / ImpLink / Pup / Chaos / NS / Ipx / Iso / Osi / Ecma / DataKit / Ccitt / Sna / DecNet / DataLink / Lat / HyperChannel / AppleTalk / NetBios / VoiceView / FireFox / Banyan / Atm / InterNetworkV6 / Cluster / Ieee12844 / Irda / NetworkDesigners / Max / Packet / ControllerAreaNetwork / Unknown]` | &#10006 |  | Specifies the addressing scheme to use in the socket |
| `Sessions[].Consumers[].Socket.BufferSize` | `integer or string` | &#10006 | 65536 | Size of the receive buffer, in bytes |
| `Sessions[].Consumers[].Socket.ReceiveTimeoutMs` | `integer or string` | &#10006 | 5000 | Timeout receiving a packet in milliseconds |
| `Sessions[].Consumers[].Socket.SeperationChar` | `string or null` | &#10006 |  | Character to seperate read buffers into messages (delimiter) - when left blank - messages will be set by default buffer seperation |
| `Sessions[].Consumers[].Socket.SocketType` | `one of [Stream / Dgram / Raw / Rdm / Seqpacket / Unknown]` | &#10006 |  | Specifies the type of socket |
| `Sessions[].Consumers[].TrinoSqlTable` | `object or string` | &#10006 |  | Consume messages from a trino sql database table |
| `Sessions[].Consumers[].TrinoSqlTable.Catalog` | `string` | &#10004 |  | The catalog that the table name in it |
| `Sessions[].Consumers[].TrinoSqlTable.ClientTag` | `string` | &#10004 |  | The client tag in the Trino, team or environment tag |
| `Sessions[].Consumers[].TrinoSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Consumers[].TrinoSqlTable.Hostname` | `string` | &#10004 |  | The hostname of the Trino |
| `Sessions[].Consumers[].TrinoSqlTable.Password` | `string` | &#10004 |  | The password to login to the Trino |
| `Sessions[].Consumers[].TrinoSqlTable.Schema` | `string` | &#10004 |  | The name of the schema that holds the table name in it |
| `Sessions[].Consumers[].TrinoSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Consumers[].TrinoSqlTable.Username` | `string` | &#10004 |  | The username to login to the Trino |
| `Sessions[].Consumers[].TrinoSqlTable.AllowNoInsertionTimeField` | `string or true/false` | &#10006 | False | Set to true to acknowledge that the table has no insertion time column and suppress the related startup warning. |
| `Sessions[].Consumers[].TrinoSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Consumers[].TrinoSqlTable.FilterSecondsBeforeRunStartTime` | `integer or string` | &#10006 | 0 | If the ReadFromRunStartTime is enabled, this property specifies how far before the start of the read action to start reading messages in seconds |
| `Sessions[].Consumers[].TrinoSqlTable.InsertionTimeField` | `string or null` | &#10006 |  | The insertion time field name, in cases where the table can be updated this will be the update time field |
| `Sessions[].Consumers[].TrinoSqlTable.InsertionTimeTimeZoneOffsetSummerTime` | `integer or string` | &#10006 | 0 | The time zone hour difference in comparison to UTC at summer time (daylight saving time) of the insertion time field |
| `Sessions[].Consumers[].TrinoSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Consumers[].TrinoSqlTable.ReadBufferSizeBytes` | `integer or string or null` | &#10006 |  | Optional Trino client result buffer budget in bytes. When omitted, the provider uses a 50 MiB buffer. This is independent of Runner result retention. |
| `Sessions[].Consumers[].TrinoSqlTable.ReadFromRunStartTime` | `string or true/false` | &#10006 | False | Whether to only read messages that arrived to the database after the start of the read action (true) or read all messages regardless of arrival time (false) |
| `Sessions[].Consumers[].TrinoSqlTable.StreamResults` | `string or true/false` | &#10006 | False | When true, rows are acquired during result enumeration. Dispose the enumerator before Disconnect. Errors can occur after earlier rows and repeat enumeration reruns the query. When false, ReadChunk materializes results before returning. Runner retains results according to its data settings. |
| `Sessions[].Consumers[].TrinoSqlTable.WhereStatement` | `string or null` | &#10006 |  | The where statement (without the where keyword) to add to the sql query to filter db query results, if no statement is given doesn't use where in the query |
| `Sessions[].Consumers[].TrinoSqlTable.ColumnsToIgnore` | `list or string` | &#10006 | [] | The columns to ignore in the sql query results, if no columns are given doesn't ignore any columns |
| `Sessions[].Consumers[].TrinoSqlTable.ColumnsToIgnore[]` | `string` | &#10006 |  |  |
| `Sessions[].Consumers[].TrinoSqlTable.ColumnsToRead` | `list or string or null` | &#10006 |  | Optional column names to select on the server. Names are quoted as identifiers, not SQL expressions. The insertion-time column is included automatically for timestamps. Null selects all columns; ColumnsToIgnore remains a client-side filter. |
| `Sessions[].Consumers[].TrinoSqlTable.ColumnsToRead[]` | `string` | &#10006 |  |  |
| `Sessions[].MockerCommands` | `list or string or null` | &#10006 |  | List of all mocker commands to run for this session. Mocker Commands trigger the mocker instance through redis api to act specific actions |
| `Sessions[].MockerCommands[]` | `object or string` | &#10006 |  |  |
| `Sessions[].MockerCommands[].Name` | `string` | &#10004 |  | The name of the mocker command |
| `Sessions[].MockerCommands[].ServerName` | `string` | &#10004 |  | The name of the mocker server to interact with |
| `Sessions[].MockerCommands[].RequestDurationMs` | `integer or string` | &#10006 | 3000 | The duration the runner will try to request the mocker server instances |
| `Sessions[].MockerCommands[].RequestRetries` | `integer or string` | &#10006 | 3 | The amount of retries the runner will try to request the mocker server instances |
| `Sessions[].MockerCommands[].Stage` | `integer or string` | &#10006 | 4 | The stage in which the Mocker Command runs at |
| `Sessions[].MockerCommands[].Command` | `object or string` | &#10004 |  | The command action to commit |
| `Sessions[].MockerCommands[].Command.ChangeActionStub` | `object or string` | &#10006 |  | Mocker 'ChangeActionStub' command properties |
| `Sessions[].MockerCommands[].Command.ChangeActionStub.ActionName` | `string` | &#10004 |  | The Action's name that is being changed |
| `Sessions[].MockerCommands[].Command.ChangeActionStub.StubName` | `string` | &#10004 |  | The Stub's Name attached to the action |
| `Sessions[].MockerCommands[].Command.Consume` | `object or string` | &#10006 |  | Mocker 'Consume' command properties |
| `Sessions[].MockerCommands[].Command.Consume.TimeoutMs` | `integer or string` | &#10004 |  | The Timeout (ms) while consuming data from Mock Servers |
| `Sessions[].MockerCommands[].Command.Consume.ActionName` | `string or null` | &#10006 |  | The Action name to consume, if not given consumes all action |
| `Sessions[].MockerCommands[].Command.Consume.InputDataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned Mocker Input data |
| `Sessions[].MockerCommands[].Command.Consume.InputDataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].MockerCommands[].Command.Consume.InputDataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].MockerCommands[].Command.Consume.InputDataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].MockerCommands[].Command.Consume.InputDeserialize` | `object or string` | &#10006 |  | The deserializer to use to deserialize the consumed input data received by the mocker |
| `Sessions[].MockerCommands[].Command.Consume.InputDeserialize.Deserializer` | `one of [Binary / Json / MessagePack / Xml / Yaml / ProtobufMessage / XmlElement]` | &#10006 |  | The deserializer type to use for deserializing. Null means no deserialization will happen. Options are all available `QaaS.Framework.Serialization` deserializers |
| `Sessions[].MockerCommands[].Command.Consume.InputDeserialize.SpecificType` | `object or string` | &#10006 |  | Configuration for making deserializer deserialize into a specific C# object, if set to null will deserialize to default deserilizer's C# object |
| `Sessions[].MockerCommands[].Command.Consume.InputDeserialize.SpecificType.TypeFullName` | `string` | &#10004 |  | The full name (including path) of the type |
| `Sessions[].MockerCommands[].Command.Consume.InputDeserialize.SpecificType.AssemblyName` | `string or null` | &#10006 |  | The name of the assembly the type is located in, If no value is given by default tries to take the entry assembly |
| `Sessions[].MockerCommands[].Command.Consume.OutputDataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned Mocker Output data |
| `Sessions[].MockerCommands[].Command.Consume.OutputDataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].MockerCommands[].Command.Consume.OutputDataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].MockerCommands[].Command.Consume.OutputDataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].MockerCommands[].Command.Consume.OutputDeserialize` | `object or string` | &#10006 |  | The deserializer to use to deserialize the consumed output data published by the mocker |
| `Sessions[].MockerCommands[].Command.Consume.OutputDeserialize.Deserializer` | `one of [Binary / Json / MessagePack / Xml / Yaml / ProtobufMessage / XmlElement]` | &#10006 |  | The deserializer type to use for deserializing. Null means no deserialization will happen. Options are all available `QaaS.Framework.Serialization` deserializers |
| `Sessions[].MockerCommands[].Command.Consume.OutputDeserialize.SpecificType` | `object or string` | &#10006 |  | Configuration for making deserializer deserialize into a specific C# object, if set to null will deserialize to default deserilizer's C# object |
| `Sessions[].MockerCommands[].Command.Consume.OutputDeserialize.SpecificType.TypeFullName` | `string` | &#10004 |  | The full name (including path) of the type |
| `Sessions[].MockerCommands[].Command.Consume.OutputDeserialize.SpecificType.AssemblyName` | `string or null` | &#10006 |  | The name of the assembly the type is located in, If no value is given by default tries to take the entry assembly |
| `Sessions[].MockerCommands[].Command.TriggerAction` | `object or string` | &#10006 |  | Mocker 'TriggerAction' command properties |
| `Sessions[].MockerCommands[].Command.TriggerAction.ActionName` | `string` | &#10004 |  | The Action's name that is being triggered |
| `Sessions[].MockerCommands[].Command.TriggerAction.TimeoutMs` | `integer or string` | &#10006 | 0 | The time to enable the action for in milliseconds |
| `Sessions[].MockerCommands[].Redis` | `object or string` | &#10004 |  | The server controller redis API |
| `Sessions[].MockerCommands[].Redis.Host` | `string` | &#10004 |  | Redis hostname (should contain the port too for example: - 'host1:8080') |
| `Sessions[].MockerCommands[].Redis.AbortOnConnectFail` | `string or true/false` | &#10006 | True | If true, connect will not create connection while no servers are available |
| `Sessions[].MockerCommands[].Redis.AsyncTimeoutMs` | `integer or string` | &#10006 | 5000 | Timeout to allow for asynchronous operations |
| `Sessions[].MockerCommands[].Redis.ClientName` | `string or null` | &#10006 |  | Identification for the connection within redis |
| `Sessions[].MockerCommands[].Redis.ConnectRetry` | `integer or string` | &#10006 | 3 | The number of times to repeat connect attempts during initial connect |
| `Sessions[].MockerCommands[].Redis.KeepAliveSeconds` | `integer or string` | &#10006 | 60 | Time at which to send a message to help keep alive |
| `Sessions[].MockerCommands[].Redis.Password` | `string or null` | &#10006 |  | Password for the redis server |
| `Sessions[].MockerCommands[].Redis.RedisDataBase` | `integer or string` | &#10006 | 0 | Redis database to use |
| `Sessions[].MockerCommands[].Redis.Ssl` | `string or true/false` | &#10006 | False | Specifies whether SSL encryption should be used |
| `Sessions[].MockerCommands[].Redis.SslHost` | `string or null` | &#10006 |  | Enforces a preticular SSL host identity on the server's certificate |
| `Sessions[].MockerCommands[].Redis.Username` | `string or null` | &#10006 |  | User for the redis server |
| `Sessions[].Probes` | `list or string or null` | &#10006 |  | List of all probes to build and run for this session. Probes are hook methods that do not return data, and can be integrated inside session run |
| `Sessions[].Probes[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Probes[].Name` | `string` | &#10004 |  | The name of the probe |
| `Sessions[].Probes[].Probe` | `string` | &#10004 |  | The name of the probe to use |
| `Sessions[].Probes[].ProbeConfiguration` | `object or string or null` | &#10006 |  | Implementation configuration for the probe, the configuration given here is loaded into the provided probe dynamically. |
| `Sessions[].Probes[].Stage` | `integer or string` | &#10006 | 3 | The stage in which the Probe runs at |
| `Sessions[].Probes[].DataSourceNames` | `list or string` | &#10006 |  | Names of the pre defined data sources to pass to the probe |
| `Sessions[].Probes[].DataSourceNames[]` | `string` | &#10006 |  |  |
| `Sessions[].Probes[].DataSourcePatterns` | `list or string` | &#10006 |  | Regex patterns of data sources |
| `Sessions[].Probes[].DataSourcePatterns[]` | `string` | &#10006 |  |  |
| `Sessions[].Publishers` | `list or string or null` | &#10006 |  | List of all publishers to build and run for this session. Publishers iterate over data and use protocols to send it to the application |
| `Sessions[].Publishers[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Name` | `string` | &#10004 |  | The name of the publisher |
| `Sessions[].Publishers[].Iterations` | `integer or string` | &#10006 | 1 | How much iterations of the publishing action to execute |
| `Sessions[].Publishers[].Loop` | `string or true/false` | &#10006 | False | Whether to publish in loop |
| `Sessions[].Publishers[].SleepTimeMs` | `integer or string` | &#10006 | 0 | The time to sleep in milliseconds in between iterations |
| `Sessions[].Publishers[].Stage` | `integer or string` | &#10006 | 1 | The stage in which the Publisher runs at |
| `Sessions[].Publishers[].DataSourceNames` | `list or string or null` | &#10006 |  | The name of the data sources to publish the data of in the order their data will be published |
| `Sessions[].Publishers[].DataSourceNames[]` | `string` | &#10006 |  |  |
| `Sessions[].Publishers[].DataSourcePatterns` | `list or string or null` | &#10006 |  | Patterns of the names of data sources to publish the data of off |
| `Sessions[].Publishers[].DataSourcePatterns[]` | `string` | &#10006 |  |  |
| `Sessions[].Publishers[].Policies` | `list or string` | &#10006 |  | List of policies to use when communicating with this action's protocol |
| `Sessions[].Publishers[].Policies[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance` | `object or string` | &#10006 |  | This policy executes actions in separate stages, each stage has a rate in which to execute the actions included in it and a count or timeout to know after how many actions or after how much time to end the stage and move to the next. |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance.Stages` | `list or string or null` | &#10006 |  | The stages of publishing information, in each stage the messages will be publishedwith a given rate untill 'Amount' messages are generated or untill 'TimeoutMs' is reached |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance.Stages[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance.Stages[].Rate` | `number or string` | &#10004 |  | The amount of actions to perform every `TimeIntervalMs` milliseconds |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance.Stages[].Amount` | `integer or string or null` | &#10006 |  | The number of times to perform action |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance.Stages[].TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Publishers[].Policies[].AdvancedLoadBalance.Stages[].TimeoutMs` | `integer or string or null` | &#10006 |  | The time in milliseconds before stopping the communication action |
| `Sessions[].Publishers[].Policies[].Count` | `object or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Policies[].Count.Count` | `integer or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Policies[].IncreasingLoadBalance` | `object or string` | &#10006 |  | This policy is in charge of controlling the rate in which the action is repeatedly executed and increasing it overtime |
| `Sessions[].Publishers[].Policies[].IncreasingLoadBalance.MaxRate` | `integer or string` | &#10004 |  | The maximum amount of actions to perform every TimeIntervalMs milliseconds |
| `Sessions[].Publishers[].Policies[].IncreasingLoadBalance.StartRate` | `integer or string` | &#10004 |  | The initial amount of actions to perform every TimeIntervalMs milliseconds |
| `Sessions[].Publishers[].Policies[].IncreasingLoadBalance.RateIncrease` | `integer or string or null` | &#10006 | 1 | How much to increase the rate every RateIncreaseIntervalMs |
| `Sessions[].Publishers[].Policies[].IncreasingLoadBalance.RateIncreaseIntervalMs` | `number or string` | &#10006 | 1000 | How often to increase the rate by RateIncrease in milliseconds |
| `Sessions[].Publishers[].Policies[].IncreasingLoadBalance.TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Publishers[].Policies[].LoadBalance` | `object or string` | &#10006 |  | This policy is in charge of controlling the rate in which the action is repeatedly executed |
| `Sessions[].Publishers[].Policies[].LoadBalance.Rate` | `number or string` | &#10004 |  | The amount of actions to perform every `TimeIntervalMs` milliseconds |
| `Sessions[].Publishers[].Policies[].LoadBalance.TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Publishers[].Policies[].Timeout` | `object or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Policies[].Timeout.TimeoutMs` | `integer or string` | &#10006 |  |  |
| `Sessions[].Publishers[].Chunk` | `object or string` | &#10006 |  | Determines whether the publisher acts as a chunk publisher |
| `Sessions[].Publishers[].Chunk.ChunkSize` | `integer or string` | &#10004 |  | The size of the chunk to use |
| `Sessions[].Publishers[].Chunk.MaxBytes` | `integer or string or null` | &#10006 |  | Optional maximum serialized body bytes per chunk, in addition to ChunkSize. Byte arrays use their length, strings use UTF-8 and structured bodies use JSON size. Excludes protocol envelopes and total session retention. A single oversized body fails rather than exceeding the limit. When omitted, ChunkSize is the only chunk-size limit. |
| `Sessions[].Publishers[].DataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned published data |
| `Sessions[].Publishers[].DataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].Publishers[].DataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].Publishers[].DataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].Publishers[].ElasticIndex` | `object or string` | &#10006 |  | Publishes documents to an elastic index |
| `Sessions[].Publishers[].ElasticIndex.IndexName` | `string` | &#10004 |  | Name of the index to publish documents to. if the index doesn't exist, it will create the index |
| `Sessions[].Publishers[].ElasticIndex.Password` | `string` | &#10004 |  | The password of the elasticsearch |
| `Sessions[].Publishers[].ElasticIndex.Url` | `string` | &#10004 |  | The url of the elasticsearch |
| `Sessions[].Publishers[].ElasticIndex.Username` | `string` | &#10004 |  | The username of the elasticsearch |
| `Sessions[].Publishers[].ElasticIndex.BatchSize` | `integer or string or null` | &#10006 |  | Batch size of publishing actions to the elastic index, when configured to null all generation data is considered as one batch |
| `Sessions[].Publishers[].ElasticIndex.PublishAsync` | `string or true/false` | &#10006 | False | Whether to publish to elastic asynchronously (faster but dosen't publish by the given order) |
| `Sessions[].Publishers[].ElasticIndex.RequestTimeoutMs` | `integer or string` | &#10006 | 30000 | The timeout in milliseconds on the requests sent to the elastic |
| `Sessions[].Publishers[].KafkaTopic` | `object or string` | &#10006 |  | Publishes messages to a kafka topic |
| `Sessions[].Publishers[].KafkaTopic.Password` | `string` | &#10004 |  | Kafka Service with read permissions for the topic's password |
| `Sessions[].Publishers[].KafkaTopic.TopicName` | `string` | &#10004 |  | Name of the topic to read messages from |
| `Sessions[].Publishers[].KafkaTopic.Username` | `string` | &#10004 |  | Kafka Service with read permissions for the topic's username |
| `Sessions[].Publishers[].KafkaTopic.Acks` | `one of [None / Leader / All]` | &#10006 |  | Optional broker acknowledgement policy. When omitted, the Kafka client default applies. |
| `Sessions[].Publishers[].KafkaTopic.BatchSize` | `integer or string or null` | &#10006 |  | Optional producer batch size in bytes, distinct from Runner ChunkSize. Omitted uses the Kafka client default. |
| `Sessions[].Publishers[].KafkaTopic.CompressionLevel` | `integer or string` | &#10006 |  | Compression level for selected CompressionType algorithm, higher values will result in better compression at the cost of more CPU usage. |
| `Sessions[].Publishers[].KafkaTopic.CompressionType` | `one of [None / Gzip / Snappy / Lz4 / Zstd]` | &#10006 |  | Compression type to use before sending messages |
| `Sessions[].Publishers[].KafkaTopic.DefaultKafkaKey` | `string or null` | &#10006 |  | The default kafka message key given if no key is given in the generated data under `MetaData` in the kafka key field |
| `Sessions[].Publishers[].KafkaTopic.EnableIdempotence` | `string or true/false or null` | &#10006 |  | Optional idempotent producer. The Kafka client validates compatibility with acknowledgements and in-flight limits. |
| `Sessions[].Publishers[].KafkaTopic.FlushTimeoutMs` | `integer or string or null` | &#10006 |  | Optional flush deadline in milliseconds. Disconnect fails if records remain undelivered. When omitted, Disconnect waits for the producer flush without a deadline. |
| `Sessions[].Publishers[].KafkaTopic.Headers` | `object or string or null` | &#10006 |  | Default Headers to send messages with, if the message doesn't contain any Headers in its MetaData these Headers are used |
| `Sessions[].Publishers[].KafkaTopic.LingerMs` | `number or string or null` | &#10006 |  | Optional producer batching delay in milliseconds. Omitted uses the Kafka client default. |
| `Sessions[].Publishers[].KafkaTopic.MaxInFlight` | `integer or string or null` | &#10006 |  | Optional maximum in-flight requests per broker connection. Omitted uses the Kafka client default. |
| `Sessions[].Publishers[].KafkaTopic.MessageMaxBytes` | `integer or string` | &#10006 | 1000000 | Maximum allowed Kafka message size in bytes (librdkafka `message.max.bytes`). Valid range is 1000 to 1000000000; must not exceed broker/topic limits. |
| `Sessions[].Publishers[].KafkaTopic.MessageSendMaxRetries` | `integer or string` | &#10006 | 10 | Max amount of retries when message send to Kafka Topic failed. |
| `Sessions[].Publishers[].KafkaTopic.MessageSendRetriesIntervalMs` | `integer or string` | &#10006 | 1000 | Time interval in milliseconds to wait between each retry of Kafka Topic message send. |
| `Sessions[].Publishers[].KafkaTopic.MessageTimeoutMs` | `integer or string or null` | &#10006 |  | Optional delivery timeout in milliseconds. Omitted uses the Kafka client default. |
| `Sessions[].Publishers[].KafkaTopic.Partition` | `integer or string` | &#10006 | -1 | The Kafka partition to produce to, by default -1 is treated as Partition.Any which will mean it uses an unspecified / unknown partition. |
| `Sessions[].Publishers[].KafkaTopic.QueueBufferingBackpressureThreshold` | `integer or string` | &#10006 | 1 | The threshold of outstanding not yet transmitted broker requests needed to backpressure the producer's message accumulator. |
| `Sessions[].Publishers[].KafkaTopic.QueueBufferingMaxKbytes` | `integer or string` | &#10006 | 1048576 | Maximum total message size sum allowed on the inner producer queue. |
| `Sessions[].Publishers[].KafkaTopic.QueueBufferingMaxMessages` | `integer or string` | &#10006 | 100000 | Maximum number of messages allowed on the inner producer queue. A value of 0 disables this limit. |
| `Sessions[].Publishers[].KafkaTopic.ReportDeliveryErrors` | `string or true/false` | &#10006 | False | Report asynchronous delivery failures on a subsequent Send or Disconnect. Send completes when the record is enqueued; broker delivery is asynchronous. |
| `Sessions[].Publishers[].KafkaTopic.SaslMechanism` | `one of [Gssapi / Plain / ScramSha256 / ScramSha512 / OAuthBearer]` | &#10006 |  | The Sasl mechanism used in the kafka |
| `Sessions[].Publishers[].KafkaTopic.SecurityProtocol` | `one of [Plaintext / Ssl / SaslPlaintext / SaslSsl]` | &#10006 |  | The Sasl's security protocol |
| `Sessions[].Publishers[].KafkaTopic.HostNames` | `list or string` | &#10004 |  | List of the kafka hostnames (each hostname should contain the port too for example: - 'host1:8080' |
| `Sessions[].Publishers[].KafkaTopic.HostNames[]` | `string` | &#10006 |  |  |
| `Sessions[].Publishers[].MongoDbCollection` | `object or string` | &#10006 |  | Publishes messages to an MongoDb collection |
| `Sessions[].Publishers[].MongoDbCollection.CollectionName` | `string` | &#10004 |  | The collection to insert data to |
| `Sessions[].Publishers[].MongoDbCollection.ConnectionString` | `string` | &#10004 |  | The connection string to the MongoDb server |
| `Sessions[].Publishers[].MongoDbCollection.DatabaseName` | `string` | &#10004 |  | The DB to insert data to |
| `Sessions[].Publishers[].MongoDbCollection.BypassDocumentValidation` | `string or true/false or null` | &#10006 |  | Optional MongoDB document-validation bypass. When omitted, the driver/server default applies. |
| `Sessions[].Publishers[].MongoDbCollection.IsOrdered` | `string or true/false` | &#10006 | True | Keep ordered InsertMany behavior. False permits unordered insertion and can change partial-failure/order semantics. |
| `Sessions[].Publishers[].MongoDbCollection.UseBsonDocumentDirectly` | `string or true/false` | &#10006 | False | For BsonDocument bodies, clone and insert BSON directly without a JSON round trip. Other body types retain JSON conversion. When false, all bodies are converted through JSON. |
| `Sessions[].Publishers[].MsSqlTable` | `object or string` | &#10006 |  | Publishes messages to an mssql database table |
| `Sessions[].Publishers[].MsSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Publishers[].MsSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Publishers[].MsSqlTable.ColumnTypes` | `object or string or null` | &#10006 |  | Optional column-name to SQL-type mapping for publisher inserts. Type expressions are trusted SQL configuration in the target database's dialect. A nonempty map uses SQL CAST instead of automatic inference and makes chunk sends use row inserts. Omitted or empty maps preserve the existing bulk behavior. |
| `Sessions[].Publishers[].MsSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Publishers[].MsSqlTable.IsUDTInsertion` | `string or true/false` | &#10006 | False | Determines whether User-Defined Type (UDT) insertion is required. If UDT insertion is not necessary, it is recommended to set this property to false. UDT insertion can slow down data insertion, especially for large datasets. Therefore, it is recommended to only use UDT insertion when necessary. |
| `Sessions[].Publishers[].MsSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Publishers[].OracleSqlTable` | `object or string` | &#10006 |  | Publishes messages to an oracle sql database table |
| `Sessions[].Publishers[].OracleSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Publishers[].OracleSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Publishers[].OracleSqlTable.ColumnTypes` | `object or string or null` | &#10006 |  | Optional column-name to SQL-type mapping for publisher inserts. Type expressions are trusted SQL configuration in the target database's dialect. A nonempty map uses SQL CAST instead of automatic inference and makes chunk sends use row inserts. Omitted or empty maps preserve the existing bulk behavior. |
| `Sessions[].Publishers[].OracleSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Publishers[].OracleSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Publishers[].Parallel` | `object or string` | &#10006 |  | Optional worker limit for this publisher. Omit for sequential execution. Workers send individual items or chunks on the action's shared sender; completion order is not guaranteed. |
| `Sessions[].Publishers[].Parallel.Parallelism` | `integer or string` | &#10004 |  | Maximum concurrent workers within one publisher or transaction action. A chunk publisher assigns one chunk to each worker. Each action uses its own worker limit; protocol connection limits can further serialize operations. |
| `Sessions[].Publishers[].PostgreSqlTable` | `object or string` | &#10006 |  | Publishes messages to a postgresql database table |
| `Sessions[].Publishers[].PostgreSqlTable.ConnectionString` | `string` | &#10004 |  | The connection string to the database |
| `Sessions[].Publishers[].PostgreSqlTable.TableName` | `string` | &#10004 |  | The table to insert data to |
| `Sessions[].Publishers[].PostgreSqlTable.ColumnTypes` | `object or string or null` | &#10006 |  | Optional column-name to SQL-type mapping for publisher inserts. Type expressions are trusted SQL configuration in the target database's dialect. A nonempty map uses SQL CAST instead of automatic inference and makes chunk sends use row inserts. Omitted or empty maps preserve the existing bulk behavior. |
| `Sessions[].Publishers[].PostgreSqlTable.CommandTimeoutSeconds` | `integer or string` | &#10006 | 30 | The wait time (in seconds) before terminating the attempt to execute an sql copy/insertion command and generating an error |
| `Sessions[].Publishers[].PostgreSqlTable.ParameterizeRows` | `string or true/false` | &#10006 | False | Bind every value in singular row INSERTs as data. When false, columns without an explicit ColumnTypes entry use date/UDT expression inference. Chunk sends use native bulk operations when ColumnTypes is empty and typed row transactions when ColumnTypes has entries. |
| `Sessions[].Publishers[].RabbitMq` | `object or string` | &#10006 |  | Publishes messages to a rabbitmq |
| `Sessions[].Publishers[].RabbitMq.Host` | `string` | &#10004 |  | Rabbitmq hostname |
| `Sessions[].Publishers[].RabbitMq.AppId` | `string or null` | &#10006 |  | Default AppId to send messages with, if the message doesn't contain AppId in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.Arguments` | `object or string or null` | &#10006 |  | Custom queue declaration arguments / x-arguments (e.g. x-message-ttl, x-dead-letter-exchange, x-max-length, etc.) |
| `Sessions[].Publishers[].RabbitMq.AutoDelete` | `string or true/false` | &#10006 | False | Whether the queue is auto-deleted when all consumers unsubscribe |
| `Sessions[].Publishers[].RabbitMq.ClusterId` | `string or null` | &#10006 |  | Default ClusterId to send messages with, if the message doesn't contain ClusterId in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.ContentEncoding` | `string or null` | &#10006 |  | Default ContentEncoding to send messages with, if the message doesn't contain ContentEncoding in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.ContentType` | `string or null` | &#10006 |  | Default ContentType to send messages with, if the message doesn't contain ContentType in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.ContinuationTimeoutSeconds` | `integer or string` | &#10006 | 5 | Amount of time protocol operations (e.g. queue.declare) are allowed to take before timing out in seconds |
| `Sessions[].Publishers[].RabbitMq.CorrelationId` | `string or null` | &#10006 |  | Default CorrelationId to send messages with, if the message doesn't contain CorrelationId in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.DeliveryMode` | `integer or string or null` | &#10006 |  | Default DeliveryMode to send messages with. Valid values are 1 (transient) and 2 (persistent). If the message doesn't contain DeliveryMode in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.Durable` | `string or true/false` | &#10006 | False | Whether the queue is durable (survives broker restart) |
| `Sessions[].Publishers[].RabbitMq.ExchangeName` | `string or null` | &#10006 |  | Name of the exchange to send messages toCannot be set if configured QueueName to read from. |
| `Sessions[].Publishers[].RabbitMq.Exclusive` | `string or true/false` | &#10006 | False | Whether the queue is exclusive (used by only one connection and deleted when connection closes) |
| `Sessions[].Publishers[].RabbitMq.Expiration` | `string or null` | &#10006 |  | Default Message expiration duration to send messages with, if the message doesn't contain any Expiration in its MetaData this Expiration is used |
| `Sessions[].Publishers[].RabbitMq.HandshakeContinuationTimeoutSeconds` | `integer or string` | &#10006 | 10 | Amount of time protocol handshake operations are allowed to take before timing out in seconds |
| `Sessions[].Publishers[].RabbitMq.Headers` | `object or string or null` | &#10006 |  | Default Headers to send messages with, if the message doesn't contain any Headers in its MetaData these Headers are used |
| `Sessions[].Publishers[].RabbitMq.MessageId` | `string or null` | &#10006 |  | Default MessageId to send messages with, if the message doesn't contain MessageId in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.Password` | `string` | &#10006 | admin | Rabbitmq password |
| `Sessions[].Publishers[].RabbitMq.Persistent` | `string or true/false or null` | &#10006 |  | Default Persistent flag to send messages with, if the message doesn't contain Persistent or DeliveryMode in its MetaData this one is Used. DeliveryMode takes precedence when both are configured. |
| `Sessions[].Publishers[].RabbitMq.Port` | `integer or string` | &#10006 | 5672 | Rabbitmq Amqp port |
| `Sessions[].Publishers[].RabbitMq.Priority` | `integer or string or null` | &#10006 |  | Default Priority to send messages with, if the message doesn't contain Priority in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.PublisherConfirms` | `string or true/false` | &#10006 | False | Wait for a broker publisher confirmation and report returned/unroutable messages. When false, Send completes without waiting for a broker confirmation. Shared-channel sends are serialized; this is a durability option, not a throughput guarantee. |
| `Sessions[].Publishers[].RabbitMq.QueueName` | `string or null` | &#10006 |  | Name of the queue to send messages to. Cannot be set if configured ExchangeName to read from. |
| `Sessions[].Publishers[].RabbitMq.ReplyTo` | `string or null` | &#10006 |  | Default ReplyTo to send messages with, if the message doesn't contain ReplyTo in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.RequestedConnectionTimeoutSeconds` | `integer or string` | &#10006 | 5 | Timeout setting for connection attempts in seconds |
| `Sessions[].Publishers[].RabbitMq.RoutingKey` | `string` | &#10006 | / | Default routing key to send mesages to the exchange with, if the message doesn't contain any RoutingKey in its MetaData this routing key is used |
| `Sessions[].Publishers[].RabbitMq.TimestampUnixTime` | `integer or string or null` | &#10006 |  | Default RabbitMQ timestamp as Unix time seconds, if the message doesn't contain TimestampUnixTime in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.Type` | `string or null` | &#10006 |  | Default Type to send messages with, if the message doesn't contain Type in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.UserId` | `string or null` | &#10006 |  | Default UserId to send messages with, if the message doesn't contain UserId in its MetaData this one is Used |
| `Sessions[].Publishers[].RabbitMq.Username` | `string` | &#10006 | admin | Rabbitmq username |
| `Sessions[].Publishers[].RabbitMq.ValidateTopologyOnEveryOperation` | `string or true/false` | &#10006 | True | Check the named exchange before each send and the queue before each polling read. Set false to validate during Connect only. Subscription reads validate the queue during Connect. Queue/exchange deletion is reported by the operation that detects it. |
| `Sessions[].Publishers[].RabbitMq.VirtualHost` | `string` | &#10006 | / | Rabbitmq virual host to access during this connection |
| `Sessions[].Publishers[].Redis` | `object or string` | &#10006 |  | Publishes messages to a redis cache |
| `Sessions[].Publishers[].Redis.RedisDataType` | `one of [SetString / ListLeftPush / ListRightPush / SetAdd / HashSet / SortedSetAdd / GeoAdd]` | &#10004 |  | Redis data type to use, define the function the qaas will use to send to the redis server |
| `Sessions[].Publishers[].Redis.AbortOnConnectFail` | `string or true/false` | &#10006 | True | If true, connect will not create connection while no servers are available |
| `Sessions[].Publishers[].Redis.AsyncTimeout` | `integer or string` | &#10006 | 5000 | Time(ms) to allow for asynchronous operations |
| `Sessions[].Publishers[].Redis.BatchSize` | `integer or string or null` | &#10006 |  | This property does not partition sends. Configure Publisher.Chunk.ChunkSize (and optional MaxBytes) in Runner. |
| `Sessions[].Publishers[].Redis.ClientName` | `string or null` | &#10006 |  | Identification for the connection within redis |
| `Sessions[].Publishers[].Redis.CommandFlags` | `one of [None / PreferMaster / HighPriority / FireAndForget / DemandMaster / PreferSlave / PreferReplica / DemandSlave / DemandReplica / NoRedirect / NoScriptCache]` | &#10006 |  | Specifies the command flags that should be performed, behaviour markers associated with a given command |
| `Sessions[].Publishers[].Redis.ConnectRetry` | `integer or string` | &#10006 | 3 | The number of times to repeat connect attempts during initial connect |
| `Sessions[].Publishers[].Redis.KeepAlive` | `integer or string` | &#10006 | 60 | Time (seconds) at which to send a message to help keep alive |
| `Sessions[].Publishers[].Redis.Password` | `string or null` | &#10006 |  | Password for the redis server |
| `Sessions[].Publishers[].Redis.RedisDataBase` | `integer or string` | &#10006 | 0 | Redis database to use |
| `Sessions[].Publishers[].Redis.Retries` | `integer or string` | &#10006 | 1 | How many times to retry when failing to send an item, before crash |
| `Sessions[].Publishers[].Redis.RetryIntervalMs` | `integer or string` | &#10006 | 1000 | Retries interval milliseconds |
| `Sessions[].Publishers[].Redis.Ssl` | `string or true/false` | &#10006 | False | Specifies that SSL encryption should be used |
| `Sessions[].Publishers[].Redis.SslHost` | `string or null` | &#10006 |  | Enforces a preticular SSL host identity on the server's certificate |
| `Sessions[].Publishers[].Redis.UseTransactions` | `string or true/false` | &#10006 | True | Send each chunk with a MULTI/EXEC transaction. False uses a pipelined nontransactional batch; partial writes are possible and QaaS does not automatically retry that batch. Every command result is observed in both modes. |
| `Sessions[].Publishers[].Redis.Username` | `string or null` | &#10006 |  | User for the redis server |
| `Sessions[].Publishers[].Redis.When` | `one of [Always / Exists / NotExists]` | &#10006 |  | Indicates when this operation should be performed (only some variations are legal in a given context) |
| `Sessions[].Publishers[].Redis.HostNames` | `list or string` | &#10004 |  | List of the redis hostnames (each hostname should contain the port too for example: - 'host1:8080' |
| `Sessions[].Publishers[].Redis.HostNames[]` | `string` | &#10006 |  |  |
| `Sessions[].Publishers[].S3Bucket` | `object or string` | &#10006 |  | Publishes messages to an S3 bucket |
| `Sessions[].Publishers[].S3Bucket.AccessKey` | `string` | &#10004 |  | S3 account access key |
| `Sessions[].Publishers[].S3Bucket.SecretKey` | `string` | &#10004 |  | S3 account secret access key |
| `Sessions[].Publishers[].S3Bucket.ServiceURL` | `string` | &#10004 |  | S3 service url |
| `Sessions[].Publishers[].S3Bucket.StorageBucket` | `string` | &#10004 |  | Name of S3 bucket |
| `Sessions[].Publishers[].S3Bucket.ForcePathStyle` | `string or true/false` | &#10006 | True | When true, requests will always use path style addressing |
| `Sessions[].Publishers[].S3Bucket.Prefix` | `string` | &#10006 |  | The object's naming prefix |
| `Sessions[].Publishers[].S3Bucket.Retries` | `integer or string or null` | &#10006 |  | The number of times to retry sending to S3 in case the s3 maximum IO is reached |
| `Sessions[].Publishers[].S3Bucket.S3SentObjectsNaming` | `one of [GrowingNumericalSeries / RandomGuid]` | &#10006 |  | The naming type of the object naming generator |
| `Sessions[].Publishers[].S3Bucket.S3StorageClass` | `one of [DeepArchive / Glacier / GlacierInstantRetrieval / IntelligentTiering / OneZoneInfrequentAccess / Outposts / ReducedRedundancy / Standard / StandardInfrequentAccess]` | &#10006 |  | S3 Storage Class Definitions. Options:[`Glacier` - The GLACIER storage is for object that are stored in Amazon Glacier. This storage class is for objects that are for archival purpose and get operations are rare.  Durability 99.999999999 / `Outposts` - The OUTPOSTS storage class for objects stored in a S3 Outpost / `Standard` - The STANDARD storage class, which is the default storage class for S3.  Durability 99.999999999%; Availability 99.99% over a given year/ `DeepArchive` - S3 Glacier Deep Archive provides secure, durable object storage class for long term data archival. It is the ideal storage class to make an archival, durable copy of data that rarely, if ever, needs to be accessed. It can be used as an offline backup for their most important data assets and to meet long-term retention needs. / `IntelligentTiering - IntelligentTiering makes it easy to lower your overall cost of storage by automatically placing data in the storage class that best matches the access patterns for the storage. With IntelligentTiering, you don’t need to define and manage individual policies for lifecycle data management or write code to transition objects between storage classes. Instead, you can use IntelligentTiering to manage transitions between Standard and S-IA without writing any application code. IntelligentTiering also manages transitions automatically to Glacier for long term archive in addition to S3 storage classes.` / `ReducedRedundancy` - REDUCED_REDUNDANCY provides the same availability as standard, but at a lower durability.  Durability 99.99%; Availability 99.99% over a given year. / `GlacierInstantRetrieval` - Constant GLACIER_IR for ObjectStorageClass / `StandardInfrequentAccess` - The STANDARD_IA storage is for infrequently accessed objects. This storage class is for objects that are long-lived and less frequently accessed, like backups and older data.  Durability 99.999999999%; Availability 99.9% over a given year. / `OneZoneInfrequentAccess` - The ONEZONE_IA storage is for infrequently accessed objects. It is similiar to STANDARD_IA, but only stores object data within one Availablity Zone in a given region.  Durability 99.999999999%; Availability 99% over a given year.] |
| `Sessions[].Publishers[].Serialize` | `object or string` | &#10006 |  | The serializer to use to serialize the data to publish |
| `Sessions[].Publishers[].Serialize.Serializer` | `one of [Binary / Json / MessagePack / Xml / Yaml / ProtobufMessage / XmlElement]` | &#10006 |  | The serializer type to use for serializing. Null means no serialization will happen. Options are all available `QaaS.Framework.Serialization` serializers |
| `Sessions[].Publishers[].Sftp` | `object or string` | &#10006 |  | Publishes files to a remote machine using SFTP |
| `Sessions[].Publishers[].Sftp.Hostname` | `string` | &#10004 |  | The hostname of the remote machine |
| `Sessions[].Publishers[].Sftp.Password` | `string` | &#10004 |  | The password for accessing the remote machine |
| `Sessions[].Publishers[].Sftp.Path` | `string` | &#10004 |  | The path of the relevant directory in the remote machine |
| `Sessions[].Publishers[].Sftp.Username` | `string` | &#10004 |  | The username for accessing the remote machine |
| `Sessions[].Publishers[].Sftp.NamingType` | `one of [GrowingNumericalSeries / RandomGuid]` | &#10006 |  | The naming type of the object naming generator |
| `Sessions[].Publishers[].Sftp.Port` | `integer or string` | &#10006 | 22 | The port in the remote machine |
| `Sessions[].Publishers[].Sftp.Prefix` | `string` | &#10006 |  | The object's naming prefix |
| `Sessions[].Publishers[].Sftp.UploadBufferSize` | `integer or string or null` | &#10006 |  | Optional SSH.NET upload buffer size in bytes. When omitted, the client default applies. Tune against file size, server limits and memory. |
| `Sessions[].Publishers[].Socket` | `object or string` | &#10006 |  | Publishes messages from a socket to an endpoint |
| `Sessions[].Publishers[].Socket.Host` | `string` | &#10004 |  | Socket connection endpoint hostname |
| `Sessions[].Publishers[].Socket.Port` | `integer or string` | &#10004 |  | Socket connection endpoint port |
| `Sessions[].Publishers[].Socket.ProtocolType` | `one of [IP / IPv6HopByHopOptions / Unspecified / Icmp / Igmp / Ggp / IPv4 / Tcp / Pup / Udp / Idp / IPv6 / IPv6RoutingHeader / IPv6FragmentHeader / IPSecEncapsulatingSecurityPayload / IPSecAuthenticationHeader / IcmpV6 / IPv6NoNextHeader / IPv6DestinationOptions / ND / Raw / Ipx / Spx / SpxII / Unknown]` | &#10004 |  | Specifies the protocol to use in the socket |
| `Sessions[].Publishers[].Socket.AddressFamily` | `one of [Unspecified / Unix / InterNetwork / ImpLink / Pup / Chaos / NS / Ipx / Iso / Osi / Ecma / DataKit / Ccitt / Sna / DecNet / DataLink / Lat / HyperChannel / AppleTalk / NetBios / VoiceView / FireFox / Banyan / Atm / InterNetworkV6 / Cluster / Ieee12844 / Irda / NetworkDesigners / Max / Packet / ControllerAreaNetwork / Unknown]` | &#10006 |  | Specifies the addressing scheme to use in the socket |
| `Sessions[].Publishers[].Socket.BufferSize` | `integer or string` | &#10006 | 65536 | The size of the send buffer, in bytes. Increasing it can improve sending speed substantially but will use more memory.To achieve max speed the buffer needs to be the size of all sent data combined |
| `Sessions[].Publishers[].Socket.LingerTimeSeconds` | `integer or string or null` | &#10006 |  | the number of seconds to remain connected after sending all the data, null means it does not remain connected after sending the data. |
| `Sessions[].Publishers[].Socket.NagleAlgorithm` | `string or true/false` | &#10006 | False | Whether to use the Nagle Algorithm (true) or not(false). The Nagle algorithm is a method used in TCP/IP networks to improve the efficiency of data transmission. It's designed to reduce the number of small packets that are sent over the network.The Nagle algorithm is designed to improve the efficiency of small packets, but it can sometimes cause delays in the transmission of large packets. |
| `Sessions[].Publishers[].Socket.SendTimeoutMs` | `integer or string` | &#10006 | 5000 | socket's timeout sending a packet in milliseconds |
| `Sessions[].Publishers[].Socket.SocketType` | `one of [Stream / Dgram / Raw / Rdm / Seqpacket / Unknown]` | &#10006 |  | Specifies the type of socket |
| `Sessions[].Stages` | `list or string` | &#10006 |  | Optional per-stage configuration for the session's internal action stages. Use this to override timing around a specific stage number without changing the action order. |
| `Sessions[].Stages[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Stages[].StageNumber` | `integer or string` | &#10006 |  | The internal session stage number this configuration applies to. |
| `Sessions[].Stages[].TimeoutAfter` | `integer or string or null` | &#10006 |  | Optional time in milliseconds to wait after this internal session stage completes. |
| `Sessions[].Stages[].TimeoutBefore` | `integer or string or null` | &#10006 |  | Optional time in milliseconds to wait before starting this internal session stage. |
| `Sessions[].Transactions` | `list or string or null` | &#10006 |  | List of all transactions to run build and for this session. Transactions iterate over data and use protocols to send it to the http applications, while saving the response data |
| `Sessions[].Transactions[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Name` | `string` | &#10004 |  | The communication action's name which acts as a unique identifier, used as the name of the communication action's produced input/output |
| `Sessions[].Transactions[].TimeoutMs` | `integer or string` | &#10004 |  | the consumption timeout in milliseconds (timeout is the time to wait for a response after sending a request) |
| `Sessions[].Transactions[].Iterations` | `integer or string` | &#10006 | 1 | How much iterations of the publishing action to execute |
| `Sessions[].Transactions[].Loop` | `string or true/false` | &#10006 | False | Whether to publish in loop |
| `Sessions[].Transactions[].SendEmptyRequest` | `string or true/false` | &#10006 | False | Whether to send one bodyless HTTP GET per iteration without reading from a data source |
| `Sessions[].Transactions[].SleepTimeMs` | `integer or string` | &#10006 | 0 | The time to sleep in milliseconds in between iterations |
| `Sessions[].Transactions[].Stage` | `integer or string` | &#10006 | 2 | The stage in which the Transaction runs at |
| `Sessions[].Transactions[].DataSourceNames` | `list or string or null` | &#10006 |  | The name of the data sources to publish the data of in the order their data will be published |
| `Sessions[].Transactions[].DataSourceNames[]` | `string` | &#10006 |  |  |
| `Sessions[].Transactions[].DataSourcePatterns` | `list or string or null` | &#10006 |  | Patterns of the names of data sources to publish the data of off |
| `Sessions[].Transactions[].DataSourcePatterns[]` | `string` | &#10006 |  |  |
| `Sessions[].Transactions[].Policies` | `list or string` | &#10006 |  | List of policies to use when communicating with this action's protocol |
| `Sessions[].Transactions[].Policies[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance` | `object or string` | &#10006 |  | This policy executes actions in separate stages, each stage has a rate in which to execute the actions included in it and a count or timeout to know after how many actions or after how much time to end the stage and move to the next. |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance.Stages` | `list or string or null` | &#10006 |  | The stages of publishing information, in each stage the messages will be publishedwith a given rate untill 'Amount' messages are generated or untill 'TimeoutMs' is reached |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance.Stages[]` | `object or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance.Stages[].Rate` | `number or string` | &#10004 |  | The amount of actions to perform every `TimeIntervalMs` milliseconds |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance.Stages[].Amount` | `integer or string or null` | &#10006 |  | The number of times to perform action |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance.Stages[].TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Transactions[].Policies[].AdvancedLoadBalance.Stages[].TimeoutMs` | `integer or string or null` | &#10006 |  | The time in milliseconds before stopping the communication action |
| `Sessions[].Transactions[].Policies[].Count` | `object or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Policies[].Count.Count` | `integer or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Policies[].IncreasingLoadBalance` | `object or string` | &#10006 |  | This policy is in charge of controlling the rate in which the action is repeatedly executed and increasing it overtime |
| `Sessions[].Transactions[].Policies[].IncreasingLoadBalance.MaxRate` | `integer or string` | &#10004 |  | The maximum amount of actions to perform every TimeIntervalMs milliseconds |
| `Sessions[].Transactions[].Policies[].IncreasingLoadBalance.StartRate` | `integer or string` | &#10004 |  | The initial amount of actions to perform every TimeIntervalMs milliseconds |
| `Sessions[].Transactions[].Policies[].IncreasingLoadBalance.RateIncrease` | `integer or string or null` | &#10006 | 1 | How much to increase the rate every RateIncreaseIntervalMs |
| `Sessions[].Transactions[].Policies[].IncreasingLoadBalance.RateIncreaseIntervalMs` | `number or string` | &#10006 | 1000 | How often to increase the rate by RateIncrease in milliseconds |
| `Sessions[].Transactions[].Policies[].IncreasingLoadBalance.TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Transactions[].Policies[].LoadBalance` | `object or string` | &#10006 |  | This policy is in charge of controlling the rate in which the action is repeatedly executed |
| `Sessions[].Transactions[].Policies[].LoadBalance.Rate` | `number or string` | &#10004 |  | The amount of actions to perform every `TimeIntervalMs` milliseconds |
| `Sessions[].Transactions[].Policies[].LoadBalance.TimeIntervalMs` | `integer or string` | &#10006 | 1000 | The time in milliseconds to perform `Rate` actions in |
| `Sessions[].Transactions[].Policies[].Timeout` | `object or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Policies[].Timeout.TimeoutMs` | `integer or string` | &#10006 |  |  |
| `Sessions[].Transactions[].Grpc` | `object or string` | &#10006 |  | Invokes a Grpc Method |
| `Sessions[].Transactions[].Grpc.AssemblyName` | `string` | &#10004 |  | The name of the assembly the grpc protos are defined in |
| `Sessions[].Transactions[].Grpc.Host` | `string` | &#10004 |  | Grpc server host |
| `Sessions[].Transactions[].Grpc.Port` | `integer or string` | &#10004 |  | Grpc server port |
| `Sessions[].Transactions[].Grpc.ProtoNameSpace` | `string` | &#10004 |  | The namespace the grpc protos are defined in |
| `Sessions[].Transactions[].Grpc.RpcName` | `string` | &#10004 |  | The name of the rpc to invoke |
| `Sessions[].Transactions[].Grpc.ServiceName` | `string` | &#10004 |  | The name of the service the rpc is defined in |
| `Sessions[].Transactions[].Http` | `object or string` | &#10006 |  | Sends an http request |
| `Sessions[].Transactions[].Http.BaseAddress` | `string` | &#10004 |  | The http server's address (needs to be with the protocol specification prefix http:// or https://) |
| `Sessions[].Transactions[].Http.Method` | `one of [Post / Put / Get / Delete / Head / Patch / Options]` | &#10004 |  | Default HTTP method; per-item Http.Method overrides it |
| `Sessions[].Transactions[].Http.Headers` | `object or string or null` | &#10006 |  | Default content headers to add to the http requests, replaced as a whole when item Http.Headers is non-null (empty clears defaults) |
| `Sessions[].Transactions[].Http.MessageSendRetriesIntervalMs` | `integer or string` | &#10006 | 1000 | Time interval in milliseconds to wait between each retry of http request. |
| `Sessions[].Transactions[].Http.Port` | `integer or string or null` | &#10006 | 8080 | Port override applied to BaseAddress authority; null preserves its port |
| `Sessions[].Transactions[].Http.RequestHeaders` | `object or string or null` | &#10006 |  | Default request headers to add to the http requests, replaced as a whole when item Http.RequestHeaders is non-null (empty clears defaults) |
| `Sessions[].Transactions[].Http.Retries` | `integer or string` | &#10006 | 1 | Maximum number of attempts including the initial request; only transport failures and timeouts are retried |
| `Sessions[].Transactions[].Http.Route` | `string` | &#10006 |  | Default route appended to the base path. Supports {name} placeholders from per-item Http.PathParameters. Per-item Http.Route overrides this route; Http.Uri overrides the destination. |
| `Sessions[].Transactions[].Http.JwtAuth` | `object or string` | &#10006 |  | The JWT configurations for the generation and addition of a JWT as a Bearer authorization header, if this field is not configured will not use JwtAuth |
| `Sessions[].Transactions[].Http.JwtAuth.Secret` | `string` | &#10004 |  | The JWT secret |
| `Sessions[].Transactions[].Http.JwtAuth.BuildJwtConfig` | `string or true/false` | &#10006 | True | Whether to build JWT config with claims or send the Secret value as the auth token |
| `Sessions[].Transactions[].Http.JwtAuth.Claims` | `object or string` | &#10006 |  | Custom claims of the JWT |
| `Sessions[].Transactions[].Http.JwtAuth.HierarchicalClaims` | `string or null` | &#10006 |  | Custom Hierarchical claims of the JWT, Must be a string in yaml format. When set to a non null value the Claims field will be ignored and this will be used instead. |
| `Sessions[].Transactions[].Http.JwtAuth.HttpAuthScheme` | `one of [Bearer / Basic / Digest / JWT / ApiKey / Token]` | &#10006 |  | The authorization scheme to use |
| `Sessions[].Transactions[].Http.JwtAuth.JwtAlgorithm` | `one of [HMACSHA256Algorithm]` | &#10006 |  | The JWT Algorithm algorithm used |
| `Sessions[].Transactions[].InputDataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned sent (input) data |
| `Sessions[].Transactions[].InputDataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].Transactions[].InputDataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].Transactions[].InputDataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].Transactions[].InputSerialize` | `object or string` | &#10006 |  | The serializer to use to serialize the sent data |
| `Sessions[].Transactions[].InputSerialize.Serializer` | `one of [Binary / Json / MessagePack / Xml / Yaml / ProtobufMessage / XmlElement]` | &#10006 |  | The serializer type to use for serializing. Null means no serialization will happen. Options are all available `QaaS.Framework.Serialization` serializers |
| `Sessions[].Transactions[].OutputDataFilter` | `object or string` | &#10006 |  | How to filter the properties of each returned received (output) data |
| `Sessions[].Transactions[].OutputDataFilter.Body` | `string or true/false` | &#10006 | True | Whether to keep the `Body` in the data (true) or filter it (false) |
| `Sessions[].Transactions[].OutputDataFilter.MetaData` | `string or true/false` | &#10006 | True | Whether to keep the `MetaData` in the data (true) or filter it (false) |
| `Sessions[].Transactions[].OutputDataFilter.Timestamp` | `string or true/false` | &#10006 | True | Whether to keep the `Timestamp` in the data (true) or filter it (false) |
| `Sessions[].Transactions[].OutputDeserialize` | `object or string` | &#10006 |  | The deserializer to use to deserialize the received data |
| `Sessions[].Transactions[].OutputDeserialize.Deserializer` | `one of [Binary / Json / MessagePack / Xml / Yaml / ProtobufMessage / XmlElement]` | &#10006 |  | The deserializer type to use for deserializing. Null means no deserialization will happen. Options are all available `QaaS.Framework.Serialization` deserializers |
| `Sessions[].Transactions[].OutputDeserialize.SpecificType` | `object or string` | &#10006 |  | Configuration for making deserializer deserialize into a specific C# object, if set to null will deserialize to default deserilizer's C# object |
| `Sessions[].Transactions[].OutputDeserialize.SpecificType.TypeFullName` | `string` | &#10004 |  | The full name (including path) of the type |
| `Sessions[].Transactions[].OutputDeserialize.SpecificType.AssemblyName` | `string or null` | &#10006 |  | The name of the assembly the type is located in, If no value is given by default tries to take the entry assembly |
| `Sessions[].Transactions[].Parallel` | `object or string` | &#10006 |  | Optional worker limit for this transaction. Omit for sequential execution. Workers share the transactor, and completion order is not guaranteed. |
| `Sessions[].Transactions[].Parallel.Parallelism` | `integer or string` | &#10004 |  | Maximum concurrent workers within one publisher or transaction action. A chunk publisher assigns one chunk to each worker. Each action uses its own worker limit; protocol connection limits can further serialize operations. |
| `Sessions[].Transactions[].Temporal` | `object or string` | &#10006 |  | Starts one named standalone Temporal activity per input and waits for its decoded result |
| `Sessions[].Transactions[].Temporal.ActivityName` | `string` | &#10004 |  | Registered activity name. |
| `Sessions[].Transactions[].Temporal.Namespace` | `string` | &#10004 |  | Temporal namespace containing the activity. |
| `Sessions[].Transactions[].Temporal.ScheduleToCloseTimeoutMs` | `integer or string` | &#10004 |  | Remote timeout in milliseconds, including queueing and retries. |
| `Sessions[].Transactions[].Temporal.TargetHost` | `string` | &#10004 |  | Temporal service address, including port. |
| `Sessions[].Transactions[].Temporal.TaskQueue` | `string` | &#10004 |  | Task queue polled by the customer worker. |
| `Sessions[].Transactions[].Temporal.ConfigurationDataSource` | `string or null` | &#10006 |  | Name of a source yielding one configuration item. Each activity receives (input, configuration). |
| `Sessions[].Transactions[].Temporal.Tls` | `string or true/false` | &#10006 | False | Enable TLS for the Temporal connection. Defaults to plaintext. |
| `Sessions[].Transactions[].Temporal.S3` | `object or string` | &#10006 |  | Optional external payload storage shared with the worker. |
| `Sessions[].Transactions[].Temporal.S3.AccessKey` | `string` | &#10004 |  | S3 account access key |
| `Sessions[].Transactions[].Temporal.S3.Region` | `string` | &#10004 |  | Required signing region for the Temporal S3 endpoint. |
| `Sessions[].Transactions[].Temporal.S3.SecretKey` | `string` | &#10004 |  | S3 account secret access key |
| `Sessions[].Transactions[].Temporal.S3.ServiceURL` | `string` | &#10004 |  | S3 service url |
| `Sessions[].Transactions[].Temporal.S3.StorageBucket` | `string` | &#10004 |  | Name of S3 bucket |
| `Sessions[].Transactions[].Temporal.S3.ForcePathStyle` | `string or true/false` | &#10006 | True | When true, requests will always use path style addressing |
| `Sessions[].Transactions[].Temporal.TlsCertificates` | `object or string` | &#10006 |  | Optional PEM files for custom trust and mutual TLS. Requires Tls to be enabled. |
| `Sessions[].Transactions[].Temporal.TlsCertificates.ClientCertificatePath` | `string or null` | &#10006 |  | PEM client certificate chain. Requires ClientPrivateKeyPath. |
| `Sessions[].Transactions[].Temporal.TlsCertificates.ClientPrivateKeyPath` | `string or null` | &#10006 |  | PEM client private key. Requires ClientCertificatePath. |
| `Sessions[].Transactions[].Temporal.TlsCertificates.ServerRootCaPath` | `string or null` | &#10006 |  | Optional PEM file containing trusted server root certificates. |

## Edge cases {: #edge-cases}

- Empty default cells mean the schema does not define a default value for that field.
- Required status applies to the immediate parent object shown by the property path.

## See also {: #see-also}

- [YAML scaffold](yamlView.md)
- [Overview](../overview.md)
