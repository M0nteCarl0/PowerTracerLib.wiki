Protocol description for Power tracer 1

**Table 1. Protocol packet structure**

| Byte position | Value |
| ------ | ------ |
| 0 | Command ID |
| 1 | Parametrs length |
| 2:65 |Parametrs Payload| 


**Table 2. Device commads**

| Command ID(dec) | Send to device(parametr payload) | Receive to device(parametr payload) | Description|
| ------ | ------ | ------ | ------ |
| 13 | 4  |0 |do Arm|
| 2| 1  |0 |set Stop Bits|
| 3| 0  |0 |power Up|
| 4| 0  |0 |power Down|
| 5| 0  |0 |reset Card|
| 6| 0  |0 |reset|
| 8| 0  |0 |enable watchdog timer|
| 9| 0  |0 |disable watchdog timer|
| 10| 0  |1 |is Card Present|
| 11| 2  |2 |get Version|
| 14| 2  |2 |enable echo |
| 15| 2  |2 |disable echo|    




