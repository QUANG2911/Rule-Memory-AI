# muonroi-cli standalone binary catalog fix

Date: 2026-07-26

Local source: `C:\Users\ADMIN\OneDrive\Tài liệu\Memory Ai\external\muonroi-cli`

Local commit:

```text
5a34f69cd2bc12eea317767c5e25947e3cad8055 fix: bundle model catalog in standalone binary
```

Reason:
- Global binary was upgraded to `muonroi-cli v1.9.0`.
- Standalone binary could fail to load the model catalog when the remote catalog or sidecar file was unavailable.
- The patch imports `src/models/catalog.json` as bundled data and uses it before falling back to sidecar filesystem paths.

Validation:

```text
muonroi-cli --version -> 1.9.0
muonroi-cli models -> lists deepseek-v4-pro and deepseek-v4-flash
muonroi-cli doctor -> 10 pass, 0 warn, 0 fail
```

Storage note:
- This is stored in `QUANG2911/Rule-Memory-AI` as a personal patch artifact only.
- It was not pushed to `github.com/muonroi/muonroi-cli`.
- When a personal fork/repo exists, apply `patches/muonroi-cli/2026-07-26-bundle-model-catalog.patch` there.
