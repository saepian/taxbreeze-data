# taxbreeze-data

TaxBreeze 앱용 서명된 한국 세법 데이터. 서명이 맞지 않으면 앱이 쓰지 않음.

- `kr/manifest.json` — 지금 판 (dataVersion · lawAsOf · 묶음·서명 경로 · sha256)
- `kr/<dataVersion>/kr-taxdata.json` + `kr-taxdata.sig.json` — 판마다 묶음과 ed25519 서명 (지난 판도 남김)
