| Error Code                           | Cause                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------- |
| `ERR: 0x00 [DATA_INVALID]`             | The data that has been entered does not pass data validation tests        |
| `ERR: 0x01 [INTENT_REJECTED]`          | The data was not passed correctly with the activity's start Intent        |
| `ERR: 0x02 [NULL_ADAPTER]`             | The application could not find the Bluetooth Adapter on your device       |
| `ERR: 0x03 [PERMISSION_DENIED]`        | The application was denied permission to use Bluetooth                    |
| `ERR: 0x04 [SERVER_INACCESSIBLE]`      | The application could not find the server because it is inaccessible      |
| `ERR: 0x05 [SERVER_IN_DISCOVERY_MODE]` | The server can not accept data, its Bluetooth is in discovery mode        |
| `ERR: 0x06 [UNEXPECTED_DISCONNECT]`    | The connection to the server has unexpectedly dropped or disconnected     |
| `ERR: 0x07 [CONNECTION_RESET]`         | The Bluetooth connection has swapped targets while sending data           |
| `ERR: 0x08 [DATA_SENT_NO_FEEDBACK]`    | The data was sent to the server, but no confirmation feedback was sent    |
| `ERR: 0x09 [DATA_REJECTED]`            | The data was sent to the server, but the server has returned an exception |
| `ERR: 0x0A [DATA_TYPE_MISMATCH]`       | The server expected a different data type than what was provided          |
| `ERR: 0x0B [DATA_BOUNDS_MAX_EXCEEDED]` | The server expected a data with smaller bounds than what was provided     |
| `ERR: 0x0C [DATA_BOUNDS_MIN_EXCEEDED]` | The server expected a data with larger bounds than what was provided      |
| `ERR: 0x0D [SERVER_BLOCKED_DATABASE]`  | The server was unable to send the data provided to the database           |
| `ERR: 0x0E [SERVER_OAUTH_FAILED]`      | The server was unable to send the data provided due to bad credentials    |
| `ERR: 0x0F [SERVER_BLOCKED_DATABASE]`  | The server was unable to send data to the database                        |

