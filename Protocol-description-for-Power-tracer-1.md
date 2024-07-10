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
| 16| 1  |1 |get magic number|
| 17| 1  |0 |set parity|
| 18| 0  |1 |get parity|
| 19| 3  |0 |set transmission parameters|
| 20| 0  |3 |get transmission parameters|
| 24| 4  |0 |set dcdc shutdown duration|
| 27| 0  |0 |enable external clock|
| 28| 0  |0 |disable external clock|
| 29| 4  |0 |set external clock frequency|
| 30| 2  |0 |set gain|
| 31| 2  |0 |set offset|
| 32| 2  |0 |set voltage|
| 60| 2  |0 |enable reset feature|










 


   




