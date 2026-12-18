## Make parity for `2.6.1.sonic.4`

This version applies sonic-buildimage's Make patch series, `src/scapy.patch/series`, byte for byte.
It adds the two security patches that earlier registry versions lacked:

- `0005-Remove-object-saving-loading.patch` from [sonic-buildimage#29768](https://github.com/sonic-net/sonic-buildimage/pull/29768)
- `0006-Remove-unsafe-session-persistence.patch` from [sonic-buildimage#29961](https://github.com/sonic-net/sonic-buildimage/pull/29961)

The two earlier SONiC fixes, version discovery and the AsyncSniffer fd leak, keep their code unchanged under Make's file names.

`upstream_test`, its five test-only patches and its third-party test dependencies are removed.
Make has never run Scapy's suite (`$(SCAPY)_TEST = n`), and upstream CI runs it.
The lock now holds only the wheel build and validation tools. This also removes Brotli 1.2.0
([CVE-2026-111497](https://github.com/advisories/GHSA-9v8h-qqgm-4m35)) from the module.
`wheel_test` also checks that the persistence APIs removed by the security patches are absent from the installed wheel.
