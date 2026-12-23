# VIPERPASS — Amoy experimental sources

Source-only, offline experimental release dated 2026-12-23. No Lending deployment, live service, token sale, real assets, custody materials or compiled Lending artifacts are published here. Nothing is approved for production. No affiliation with or endorsement by Aave, Polygon, OpenZeppelin or Gnosis is implied.

## Download and verify

- [Immutable corresponding-source archive](FONTES_PRE005_SOMENTE_PARA_APROVACAO.zip), 2,874,582 bytes.
- SHA-256: `a6f8912a92fc92e0686f0507c2ff09e4cccb2abd8443594050ea3c4eb65f0501`.
- [Every archive member and its SHA-256](CONTENTS_SHA256.json): 146 entries, including 77 Solidity sources, ten JavaScript modules, two patched files and originals/diffs, configuration/build scripts, license texts, and 18 verified runtime-dependency tarballs with sources/notices.
- [Current authorization and licenses](LICENSES_AND_AUTHORIZATION.md), [own contribution scope](OWN_CONTRIBUTIONS.json).

The filename and draft metadata inside the immutable archive reflect its preparation stage. The dated authorization above records the subsequent approval to disclose the project's own contributions under MIT, preserving all third-party and combined-work obligations. This is not an MIT license for the entire archive. Read the included per-file licenses and notices.

## Reproduce locally

Extract the archive to a separate local folder. Supply your own official native solc 0.8.39; approved executable SHA-256 is `a769165dc9e2f8d006e8ff2b57bf3caf5d905530f7a3fc0e98218a8fabd892e9`. Python scripts use the standard library:

```text
python recompilar_fontes.py PATH_TO_SOLC_0.8.39
python gerar_artifacts.py
```

The Standard JSON settings in STANDARD_INPUT.json are authoritative (London, optimizer 200 and exact Yul profile, no IR). Sources are read from disk, permitting changes and recombination; modified builds require their own manifest/tests. The scripts create compiled outputs locally on the recipient's computer; none are included in this publication.

For the offline Node adapter, use Node >=24 and review app/package.json, app/package-lock.json and the 18 dependency tarballs. Provision dependencies under your own authorization, then in app run `npm run dryrun`. The package's private flag prevents accidental npm publication; it does not prohibit use under the applicable licenses. No live signer or public transmitter is enabled.

Recorded verification: native Solidity rebuild matched 79 compiled contracts from the fixed reference; 18 existing runtime packages/2,701 files matched the included verified tarballs. Source-package reproduction completed the same fixed scenario with 57 simulated deployments/261 journal entries and all four markets repaid, withdrawn, frozen/paused. Dependencies were reused locally; a clean-machine npm ci was NOT tested. These are scoped local checks, not independent audit results or additional test-case counts.

The archive and these notices are the publicly accessible corresponding source for this fixed experimental release. There is no operational website or network deployment in this repository. Four independent TEST_* mock markets, maximum LTV75%, chain80002 and disabled real assets remain the experimental constraints. All licenses allow only the rights actually granted by their respective holders; there is no grant over trademarks.
