# Sinalis v0.7.0-alpha

**Private research preview — language 0.7.0, API 1.0.1.**

Sinalis is an experimental language for reversible computation in declared models, validated mathematical shortcuts, deterministic state exploration and precomputation of known results.

## Source distribution

Download [Sinalis_Candidato_Publicacao_Privada.zip](Sinalis_Candidato_Publicacao_Privada.zip) and extract it. The archive contains the reference interpreter, local REST API, OpenAPI specification, examples, tests, research evidence, MIT license and security policy.

SHA-256: `0b8597f27e5cd53ec97d29956e9a4297f9bfd7d99943f61bca8214ab1164b32d`

## Results

- 247,483 distinct model cases, zero observed discrepancies.
- 206 language tests and 32 local HTTP API tests passed.
- Mathematical partition of 10^27 logical indices for the declared modular model, not 10^27 executed tests.

## Reproduce

Python 3.10+; from the extracted project root:

```sh
python3 -m unittest discover -s language/tests -v
python3 -m unittest discover -s api/tests -v
python3 research/campaign.py
```

## Scope

Internal review only. No independent security certification, universal performance or correctness guarantees, negative physical time, or production approval. Use local, authorized research environments.
