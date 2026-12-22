# Distributed Deadlock Detection in Go

An academic implementation of the Chandy-Misra-Haas probe idea and depth-first traversal for detecting cycles in a wait-for graph. The repository compares three approaches rather than a single service.

## Implementations

| Directory | Approach | Entry point |
| --- | --- | --- |
| `original_version/` | In-memory process graph and recursive probe propagation | `deadlock_original.go` |
| `goroutines_version/` | Concurrent simulated processes, buffered channels, probe intervals and cancellation | `deadlock.go` |
| `rpc_version/` | TCP RPC service with graph traversal, process addition and client-side measurements | `server.go`, `client.go` |

## Run the demonstrations

Install Go and run from the repository root:

```bash
go run original_version/deadlock_original.go
go run goroutines_version/deadlock.go
```

The RPC demonstration uses two terminals. Start the server first, then the client:

```bash
go run rpc_version/server.go
# second terminal
go run rpc_version/client.go
```

The server listens on port 1234 and creates a circular test topology. The client issues detection requests and reports the result, message counts and elapsed time. Use it only on a local development machine; the RPC server is a demonstration without production authentication.

The goroutine simulation sets its probe interval, timeout and duration in `Config`, then stops through context cancellation. Both demonstrations use example cyclic dependencies declared in their own `main` functions.

## Example outputs and report

![Wait-for graph](images/deadlock_graph.png)
![Original implementation output](images/original_output.png)
![Goroutine implementation output](images/goroutine_output.png)
![RPC server output](images/rpc_server_output.png)
![RPC client output](images/rpc_client_output.png)

A [written case study (PDF)](docs/Chandy%20Misra%20Haas%20AND%20Model%20Case%20Study.pdf) and editable report are in `docs/`. Future work includes fault handling, dynamic topology removal and distributed deployment validation.

These commands and architectures were checked against the source; the demonstrations were not executed in this documentation pass.

## Authors and license

N. Sai Kiran Varma, S. Siva Pravallika, Suman Panigrahi and Sravani Orugranti. Distributed under the [MIT License](LICENSE).
