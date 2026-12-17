# Scapy for SONiC

This module builds the exact Scapy source selected by SONiC's
`src/scapy` gitlink (`8e08cbf759de6709a5b4af6bea3655d293129bb4`).
The module version describes the upstream 2.6.1 source integration. The wheel
and installed Python distribution retain Make's explicit `2.6.1.dev0` version:
`scapy-2.6.1.dev0-py3-none-any.whl`.

From `2.6.1.sonic.4`, the patches are sonic-buildimage's Make series
(`src/scapy.patch/series`), copied byte for byte with Make's file names and in
Make's order. They preserve version discovery for a Git submodule, close all
AsyncSniffer sockets after open/close errors, and remove Scapy's pickle-based
object and session persistence. Earlier versions lacked the two persistence
removals and carried test-only patches for `upstream_test`.
No upstream Bazel support or compatible BCR/SONiC registry module existed at
implementation time. This entry adds only the missing integration through
`rules_python` 1.9.0 and the pinned upstream Python build frontend/backend; it
does not fork Scapy or serialize wheels itself. Scapy’s existing `pyproject.toml`
and `setup.py` remain the only package metadata definitions.

Public targets are `@scapy//:scapy` (Python library) and `@scapy//:wheel`.
The verified consumer is sonic-buildimage's docker-orchagent Python runtime,
currently fed by Make's wheel. Image integration is separate work tracked by
[issue #114](https://github.com/securely1g/sonic-buildimage/issues/114).
This producer addresses [issue #101](https://github.com/securely1g/sonic-buildimage/issues/101).
It introduces no DEB targets and changes no Make recipe.

Update the patches by copying `src/scapy.patch` from sonic-buildimage, so
the Make and Bazel wheels are built from the same patched source.

## Validation

The registry's independent AMD64 consumer builds the wheel and runs:

- `wheel_test`: compare payload inventory, bytes, modes, version, license,
  console entry points, dependencies and supported metadata with a native
  legacy `setup.py bdist_wheel` reference built from declared source and tools. Install
  the result using the upstream `installer` library; execute the installed CLI,
  decode IPv4/IPv6 packets and exercise the actual patched AsyncSniffer cleanup.
  Check that the persistence APIs removed by the security patches are absent,
  because the reference is built from the same patched source.

Like Make (`$(SCAPY)_TEST = n`), the module does not run Scapy's own test
suite; upstream CI runs it. The requirements lock contains only the wheel
build and validation tools, none of which enters the runtime wheel. Runtime
Scapy has no mandatory third-party Python requirements. This candidate claims
AMD64/Python 3.13 only.

The source action runs `python -m build --wheel --no-isolation` with pinned
frontend/backend packages, no package index access, Make's explicit version
override and a fixed source epoch. The independent legacy setup.py reference
checks its payload and metadata, including upstream Maintainer and Keywords.
No metadata or wheel serialization is reimplemented in the registry.
