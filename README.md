# VQE - Bond Length Potential Energy Scan

> Scan ground state energy across multiple bond lengths to map the potential energy surface. Runs VQE at each geometry point and plots energy vs distance. Requires dynamic Hamiltonian generation at each bond length — needs a chemistry library to compute molecular integrals.

## At a glance

| | |
|---|---|
| Slug | `vqe-bond-scan` |
| Qubits | 4 |
| Industries | chemistry |
| Techniques | vqe |
| Difficulty | intermediate |
| Computation model | gate |
| Access | `open` |
| License | Apache-2.0 |

## Circuit

_Coming soon — runnable implementation pending._

## How to run

### Python SDK

```python
from openqc import OpenQC

qc = OpenQC(api_key="oqc_...")           # see openqc.io → Settings → API Keys
result = qc.algorithm.run("vqe-bond-scan", input_data={})
print(result)
```

`input_data` is required (use `{}` if the algorithm takes no parameters).
`run()` polls until the job completes; pass `wait=False` to return the job id immediately.

### HTTP API

```bash
curl -X POST https://openqc.io/v1/jobs/algorithms/vqe-bond-scan/run \
  -H "Authorization: Bearer $OPENQC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input_data": {}, "backend": "auto"}'
```

Returns a job id; poll `GET /v1/jobs/{job_id}` until `status=completed`.

### CLI

A dedicated `openqc algorithm run ...` command is on the roadmap (Phase 9). Until then, use the SDK or HTTP examples above.

## References

- https://www.nature.com/articles/nature23879

---
Maintained by the OpenQC team. See [CONTRIBUTING.md](https://github.com/openqc-io/algorithms-index/blob/main/CONTRIBUTING.md) for how to propose changes.
