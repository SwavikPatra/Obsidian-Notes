# gRPC and Protobuf

Part of [[00 Index]] · Previous: [[API Gateway]] · Next: [[HTTP2 and Service Discovery]]

*From: gRPC, Protobuf, HTTP/2 and Service Discovery: Quick Notes*

## 1. gRPC vs REST

| | REST (typical) | gRPC |
|---|---|---|
| Transport | HTTP/1.1 or HTTP/2 | HTTP/2 only |
| Data format | JSON (text) | Protobuf (binary) |
| Contract | Optional (OpenAPI) | Required (`.proto`) |
| Code generation | Optional | Built in, many languages |
| Streaming | Limited | Native, both directions |
| Browser support | Native | Limited (needs gRPC-Web proxy) |
| Debugging | Easy (curl, browser) | Harder (binary) |
| Best for | Public APIs, browser clients | Internal service-to-service calls |

gRPC is an RPC framework built on top of HTTP/2. It is **not** the same thing as HTTP/2.

Pick gRPC for internal microservice calls where speed and strict contracts matter. Pick REST for public APIs and browsers.

### The 4 gRPC call types

- **Unary:** 1 request, 1 response (most common).
- **Server streaming:** 1 request, many responses (feeds, history).
- **Client streaming:** many requests, 1 response (uploads, batched data).
- **Bidirectional streaming:** many requests, many responses (chat, real-time sync).

### Built-in features

Deadlines/timeouts, cancellation, metadata (like headers), standard status codes, pluggable auth, retries and load balancing.

## 2. Protocol Buffers (.proto)

A `.proto` file is the contract: it describes what can be called and the data shapes. It contains no logic and no server address.

```protobuf
syntax = "proto3";
package payment;
option go_package = "example.com/payment/paymentpb";

service PaymentService {
  rpc Charge (ChargeRequest) returns (ChargeResponse);                  // unary
  rpc GetPaymentHistory (HistoryRequest) returns (stream ChargeResponse); // server streaming
}

message ChargeRequest {
  string order_id = 1;
  int64 amount_in_paise = 2;
  string currency = 3;
}

message ChargeResponse {
  string payment_id = 1;
  Status status = 2;
}

message HistoryRequest { string customer_id = 1; }

enum Status {
  STATUS_UNSPECIFIED = 0;   // first enum value must be 0
  SUCCESS = 1;
  FAILED = 2;
}
```

### Syntax points

- `syntax = "proto3"`: protobuf version.
- `service` / `rpc`: the callable methods (like an interface). `stream` marks streaming.
- `message`: a data structure (like a class or struct).
- Field numbers (`= 1`, `= 2`): sent on the wire instead of field names. They identify the field.
- Other types: `repeated` (list), `map<k,v>`, nested messages, `oneof`, `optional`, `bool`, `string`, `bytes`, `int32`/`int64`, `float`/`double`.

### Compatibility rules

- Never change or reuse a field number once live.
- Adding new fields with new numbers is safe (backward and forward compatible).
- Use `reserved` for removed field numbers or names.

### Workflow

1. Both sides agree on the contract and write the `.proto` once.
2. Run `protoc` (or Buf) with a language plugin at build time. This creates message classes, a server skeleton and a client stub.
3. Server implements the methods. Client calls the generated stub as if it were a local function.
4. Regenerate whenever the `.proto` changes.

### Client flow

```
address -> open connection -> create generated client -> call method
```

The address comes from env variable, config, DNS or service discovery. It is never in the `.proto`.

Create the connection once at startup and reuse it for all calls.

## 5. Quick Interview Answers (gRPC)

- **gRPC vs REST?** gRPC uses HTTP/2 + protobuf with a strict contract and streaming, so it suits internal calls. REST uses JSON and is easy and universal, so it suits public APIs.
- **Is gRPC just HTTP/2?** No. It runs on HTTP/2 and adds protobuf, code generation, call types, deadlines and status codes.
- **Does the .proto contain the server address?** No. The address is given in client code or config when opening the connection.
- **What is a field number for?** It identifies the field on the wire. Never change or reuse it.

The remaining quick answers (HTTP/2 and service discovery) are in [[HTTP2 and Service Discovery]].
