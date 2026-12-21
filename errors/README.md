# Katalog błędów `personauth/pay-idcard-pl`

Maszynowo weryfikowany katalog błędów zgodny ze standardem `wellmanifest/logs`: [`catalog.v1.json`](catalog.v1.json).

| Kod błędu | HTTP | Znaczenie | Runbook |
| --- | --- | --- | --- |
| `PAYIDCARD-AUTH-REQUIRED` | `401` Auth | Niezalogowany dostęp do kanału `pay.idcard.pl` | [PAYIDCARD-AUTH-REQUIRED](runbooks/PAYIDCARD-AUTH-REQUIRED.md) |
| `PAYIDCARD-CSRF-INVALID` | `403` CSRF | Brak nagłówka `X-Pay-Channel: 1` lub niezgodny `X-CSRF` | [PAYIDCARD-CSRF-INVALID](runbooks/PAYIDCARD-CSRF-INVALID.md) |
| `PAYIDCARD-ROUTER-UNAVAILABLE` | `502` Router | Router `api.prototypowanie.pl` niedostępny lub brak sekretu HMAC | [PAYIDCARD-ROUTER-UNAVAILABLE](runbooks/PAYIDCARD-ROUTER-UNAVAILABLE.md) |
