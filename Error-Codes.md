| Error Code                           | Cause                                                                     |
| ------------------------------------ | ------------------------------------------------------------------------- |
| `ERR: 0x0 [DATA_INVALID]`             | The data that has been entered does not pass data validation tests        |
| `ERR: 0x1 [INTENT_REJECTED]`          | The data was not passed correctly with the activity's start Intent        |
| `ERR: 0x2 [NULL_ADAPTER]`             | The application could not find the Bluetooth Adapter on your device       |
| `ERR: 0x3 [PERMISSION_DENIED]`        | The application was denied permission to use Bluetooth                    |
| `ERR: 0x4 [SERVER_INACCESSIBLE]`      | The application could not find the server because it is inaccessible      |
| `ERR: 0x5 [SERVER_IN_DISCOVERY_MODE]` | The server can not accept data because its Bluetooth is in discovery mode |
| `ERR: 0x6 [UNEXPECTED_DISCONNECT]`    | The connection to the server has unexpectedly dropped or disconnected     |
| `ERR: 0x7 [CONNECTION_RESET]`         | The Bluetooth connection has swapped targets while sending data           |
| `ERR: 0x8 [DATA_SENT_NO_FEEDBACK]`    | The data was sent to the server, but no confirmation feedback was sent    |
| `ERR: 0x9 [DATA_REJECTED]`            | The data was sent to the server, but the server has returned an exception |
| `ERR: 0xA [DATA_TYPE_MISMATCH]`       | The server expected a different data type than what was provided          |
| `ERR: 0xB [DATA_BOUNDS_MAX_EXCEEDED]` | The server expected a data with smaller bounds than what was provided     |
| `ERR: 0xC [DATA_BOUNDS_MIN_EXCEEDED]` | The server expected a data with larger bounds than what was provided      |
| `ERR: 0xD [SERVER_BLOCKED_DATABASE]`  | The server was unable to send the data provided to the database           |
| `ERR: 0xE [SERVER_OAUTH_FAILED]`      | The server was unable to send the data provided due to bad credentials    |
| `ERR: 0xF [SERVER_BLOCKED_DATABASE]`  | The server was unable to send data to the database                        |

