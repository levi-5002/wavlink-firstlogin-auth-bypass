# WAVLINK FirstLogin management token issue

Independent security research concerning the WAVLINK WL-WN570HA1-B and WL-WN570HA2. This repository is not operated by WAVLINK.

## Advisory

- [FirstLogin authentication bypass in firmware M_V260622](advisories/FirstLogin-authentication-bypass.md)
- Weakness: CWE-306, Missing Authentication for Critical Function
- **CVE status:** CVE-2026-150421 assigned by VulDB ([VDB-456697](https://vuldb.com/vuln/456697)).

The advisory describes the conditions and evidence observed in an isolated firmware emulation. The WL-WN570HA1-B behavior was tested dynamically. The WL-WN570HA2 assessment is based on a byte-identical `/bin/ioos` binary and the same default `FirstLogin` setting; execution on physical hardware was not demonstrated.

Only firmware version `M_V260622` is included in the affected scope. Other WAVLINK models and versions are not claimed to be affected.

