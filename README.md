# used-deal-alert-config

중고 매물 알림 앱이 읽어 가는 판정 기준 파일입니다. `rules.json` 을 고치면 앱이 다음 검색 때 받아 갑니다.

| 항목 | 뜻 |
|---|---|
| `version` | 고칠 때마다 1 올립니다(앱 기록에 표시) |
| `cutlines` | CPU 점수 등급별 가격(원). `ram16` 은 램 16GB 이상, `ram8` 은 8GB |
| `smallSsdMinus` | SSD 256GB 이하일 때 빼는 금액 |
| `alwaysInclude` | 2022년 전이어도 보는 CPU |
| `defectWords` | 이 말이 있으면 고장품으로 보고 제외("없음"이 붙으면 통과) |
| `cosmeticParts` | 이 부위의 "깨짐"은 겉면 흠으로 보고 통과 |
| `cpuScores` | CPU 별 대략적인 성능 점수 |

가격이 5만원~500만원을 벗어나거나 형식이 틀리면 앱은 이 파일을 쓰지 않고 이전 기준을 유지합니다.
