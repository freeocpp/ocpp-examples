# OCPP examples

Ready-to-use OCPP messages for testing EV chargers and servers: OCPP 1.6 JSON requests and responses, OCPP 2.0.1 requests, error codes and a table of configuration keys.

| Folder | What is inside |
|---|---|
| [ocpp-1.6](ocpp-1.6/README.md) | 29 messages, each with a request and a response |
| [ocpp-1.6/error-codes.md](ocpp-1.6/error-codes.md) | 16 error codes with causes and checks |
| [ocpp-2.0.1](ocpp-2.0.1/README.md) | 40 server requests |
| [ocpp-2.0.1/config-keys-from-1.6.md](ocpp-2.0.1/config-keys-from-1.6.md) | 21 OCPP 1.6 keys and their 2.0.1 equivalents |

## Message format

| Type | Format | Meaning |
|---|---|---|
| 2 | `[2, "id", "Action", {data}]` | request |
| 3 | `[3, "id", {data}]` | response |
| 4 | `[4, "id", "error code", "description", {}]` | error |

## Free tools

- [Message validator](https://freeocpp.com/en/ocpp-message-validator/): paste a 1.6 message and see what is wrong with it
- [Log analyzer](https://freeocpp.com/en/ocpp-log-analyzer/): paste a station log and find errors and dropped sessions
- [FreeOCPP](https://freeocpp.com/en/): free cloud OCPP 1.6J server for up to 25 stations

## Guides

- [How to test a charger with a free OCPP server](https://freeocpp.com/en/docs/test-ocpp-charger-free/)
- [Payment terminal on an EV charger](https://freeocpp.com/en/docs/ev-charger-payment-terminal/)
- [Is a free OCPP server really free?](https://freeocpp.com/en/docs/is-free-ocpp-server-really-free/)
- [What changes in OCPP 2.0.1](https://freeocpp.com/en/docs/ocpp-2-0-1/)

These examples are maintained by FreeOCPP. The server itself is not open source and its code is not in this repository.

## Corrections

Found a mistake? Open an issue with the message name and the field.

The official specification is published by the [Open Charge Alliance](https://openchargealliance.org/). This repository is not affiliated with it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use the examples anywhere, with a link to this repository or freeocpp.com.
