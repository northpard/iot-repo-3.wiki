# Service 폴더 빠른 가이드

`service/` 는 IoT 하드웨어와 UI 를 잇는 두 레이어로 나뉩니다.

- `service/app/`: 시리얼 장치 ↔ DB ↔ REST API 백엔드
- `service/pyqt/`: Matplotlib 그래프가 포함된 PyQt 대시보드 (REST API 소비)

아래 표와 흐름도를 참고하면 주요 파일을 빠르게 파악할 수 있습니다.

## service/app/ 구성 요소
| 파일 | 역할 요약 | 주요 함수/클래스 |
| --- | --- | --- |
| `main.py` | `.env` 에서 DB/포트 설정을 읽어 `SerialMonitorApp` 실행 | `main()` |
| `app.py` | 전체 애플리케이션 오케스트레이션 (DB 핸들러, 모니터 스레드, Flask REST) | `SerialMonitorApp`, `SystemState` |
| `database.py` | PyMySQL 기반 로그 저장, 재연결 | `DatabaseHandler.connect/insert_log/close` |
| `models.py` | 큐와 파서에 쓰이는 데이터 클래스 | `CMORequest`, `SerialData` |
| `parser.py` | `TYPE,METRIC,VALUE` 시리얼 문자열을 검증/파싱 | `SerialParser.parse()` |
| `monitor.py` | 개별 보드를 읽어 파싱하고 DB/큐/ACK 처리 | `SerialMonitor.run()`, `_handle_cmd/sen/ack` |
| `queue_processor.py` | 큐에 쌓인 CMO 명령을 보드로 전송하고 ACK/타임아웃 추적 | `QueueProcessor.run()`, `handle_ack()` |
| `parser/` 하위 스크립트 | 커튼/입구 로그 업로드 도구 (분석용) | `curtain_log_uploader.py` 등 |
| `test/` | Parser 단위 테스트 | `test_app.py` |

### 백엔드 흐름 요약
1. `main.py` → `SerialMonitorApp.run()`
2. DB 연결 (`DatabaseHandler.connect`) 후, `port_config` 목록을 돌며 `SerialMonitor` 인스턴스 생성·스레드 시작
3. 각 모니터는 시리얼 라인에서 `TYPE,METRIC,VALUE` 를 읽어 `SerialParser.parse`
   - `SEN`: DB 저장 + `SystemState` 업데이트
   - `CMD`: metric 으로 대상 디바이스를 찾아 `CMORequest` 큐잉
   - `ACK`: `QueueProcessor.handle_ack` 로 재전송 여부 관리
4. `QueueProcessor` 는 큐에서 명령을 꺼내 실제 장치에 `CMO,...` 를 전송하고 ACK/타임아웃을 체크
5. Flask REST (`/api/command`, `/api/state`, `/api/health`) 가 실행되어 5000번 포트에서 요청을 처리

## service/pyqt/ 구성 요소
| 파일 | 역할 요약 | 비고 |
| --- | --- | --- |
| `dashboard.ui` | Qt Designer 로 작성된 위젯 배치 (공동현관/엘리베이터/홈/커튼) | 그대로 로드되어 `setupUi` 에서 사용 |
| `dashboard.py` | REST 호출 + 그래프·버튼 로직. `/api/command` 로 명령 전송, `/api/state` 폴링으로 UI 갱신 | `GraphCanvas`, `DisplayManager`, `Ui_Dialog` |
| `main.py` | (빈 파일) PyQt 실행 스크립트 작성 시 활용 가능 | `python dashboard.py` 로 직접 실행 가능 |
| `layout/`, `test.py` | 레이아웃 실험 및 테스트 스크립트 | 필요 시 확인 |

### 프런트 흐름 요약
1. `python service/pyqt/dashboard.py`
2. `Ui_Dialog.setupUi()` 에서 버튼 시그널을 REST POST 로 매핑 (`/api/command`)
3. 별도 스레드가 `/api/state` 를 짧은 간격으로 폴링하여 `lcdNumber_*`, 그래프, 커튼 상태 라벨을 갱신
4. 커튼 버튼은 `CMO,MOTOR,*` 와 `CMO,MODE,AUTO` 를 보내며, 방향/스텝 텔레메트리는 `progressBar_cur`·라벨에 반영

## 학습 및 탐색 팁
- **전체 플로우 이해**: "PyQt 버튼 클릭 → Flask `/api/command` → CMO 큐 → 시리얼 보드 → ACK/SEN → `/api/state` 응답 → PyQt 업데이트" 순서를 메모로 그리면 빠르게 정리됩니다.
- **상태 확인**: `/api/state` JSON 키(`device_id`, `data_type`, `metric_name`, `value`)와 PyQt 의 `DisplayManager` 처리를 비교하면 어떤 값이 어느 위젯으로 들어가는지 명확해집니다.
- **디버깅 루틴**: 아침에 `git fetch --all`, `git pull`, 그리고 `.env` 확인 후 `python service/app/main.py` + `python service/pyqt/dashboard.py` 를 동시에 실행하면 최신 상태에서 바로 실험할 수 있습니다.

필요 시 이 문서에 새로운 장치/프레임/위젯이 추가될 때마다 표를 갱신해 전체 구조를 최신으로 유지하세요.
