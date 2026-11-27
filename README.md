# ProjectKatana — Katana ZERO 역설계 (Unity 2D)

Katana ZERO의 게임플레이(한 방 사망, 공격 튕기기, 슬로우 모션, 되감기)를 분석해 Unity로 재구현한 **3인 팀 프로젝트**입니다.

[![게임플레이영상](https://img.youtube.com/vi/q32pnRAMYmU/0.jpg)](https://www.youtube.com/watch?v=q32pnRAMYmU)

| 항목 | 내용 |
|---|---|
| 엔진 | Unity (URP 2D, Light2D) |
| 기간 | 2023.08.17 ~ 2023.09.08 (약 3주) |
| 인원 | 3명 (폴더별 담당 분리: `CM` / `WG` / `SH`) |
| 버전 관리 | GitHub |

## 역할 분담

| 폴더 | 담당 | 내용 |
|---|---|---|
| **`Assets/CM`** | **유창민 (본인)** | 타이틀·스테이지 전환, HUD(타이머·배터리·글리치 UI), 레이저 트랩, 문·스위치 기믹, 2D 조명 연출, 타일맵 |
| `Assets/WG` | 팀원 | 플레이어 FSM, 공격 튕기기, 슬로우 모션, 되감기(리플레이), 이펙트 |
| `Assets/SH` | 팀원 | 적 AI(FSM), 총알, 단검 |

팀원별로 폴더를 나눠 작업 파일이 겹치지 않게 했고, 서로의 코드는 **싱글톤 매니저**(`WG_PlayerManager`, `WG_StageManager`, `CMUIManager`)로만 접근하도록 정해서 머지 충돌을 줄였습니다.

---

## 주요 기능

> 공격 튕기기, 슬로우 모션, 되감기는 팀원(WG) 담당이고, UI 배치와 효과는 본인 담당입니다.

**공격 튕기기 & 슬로우 모션**

![Katana_Counter](https://github.com/Yuchangminn1/ProjectKatana/assets/68059564/00de5e53-f8c5-480a-977f-30dfa9b51a78)

**되감기**

![Katana_Rewind](https://github.com/Yuchangminn1/ProjectKatana/assets/68059564/541f2d8d-e738-4044-a8a9-e293c0cc1d62)

**UI 배치 및 효과**

![KatanaLobby](https://github.com/Yuchangminn1/ProjectKatana/assets/68059564/bb12396b-fe79-48f9-a918-b31592dd3361)

---

## 1. 게임 흐름

```mermaid
flowchart TD
    T[타이틀 씬<br/>글리치 깜빡임 UI] -->|시작 클릭| F[타이틀 UI 상승 + 페이드 아웃<br/>CMSceneManager]
    F --> S[스테이지 시작<br/>제한 시간 타이머 가동]
    S --> P{플레이}
    P -->|적 전멸| N[Next Stage 아이콘 표시<br/>CMUIManager]
    N -->|출구 도달| S2[다음 스테이지]
    P -->|레이저/총알 피격| D[사망 → DeadImage]
    P -->|타이머 0| O[TimeOver → 강제 사망 상태]
    D --> R[되감기 연출 후 재시작]
    O --> R
    R --> S
```

---

## 2. 담당 파트 상세 (`Assets/CM`)

> 아래 코드는 핵심만 보이도록 줄인 것입니다. 전체 코드는 [`Assets/CM/CMScript`](Assets/CM/CMScript)에 있습니다.

### 2-1. HUD — 제한 시간 & 배터리 (`CMPlayerBlinkUI`)

```mermaid
flowchart LR
    U[Update] --> A{플레이어 사망?}
    A -- Yes --> DI[DeadImage 표시]
    A -- No --> B{슬로우 모션 중?}
    B -- Yes --> C[unscaledDeltaTime으로 감소]
    B -- No --> E[deltaTime으로 감소]
    C & E --> G{타이머 ≤ 0}
    G -- Yes --> H[TimeOver 이미지<br/>플레이어 FSM → DeadStart]
```

슬로우 모션 중에는 `Time.timeScale`이 내려가므로 **`unscaledDeltaTime`** 으로 계산합니다. 그래서 슬로우 모션을 써도 제한 시간이 실제 시간 기준으로 흐릅니다(원작과 같은 동작).
시간이 다 되면 팀원이 만든 플레이어 FSM의 `deadStartState`로 전환해서 사망 처리를 그쪽 로직에 맡깁니다.

```csharp
public void CMOnTimer()
{
    if (WG_PlayerManager.instance.player.isDead) return;

    if (WG_PlayerManager.instance.player.isBulletTime)
        timeSlider.value -= Time.unscaledDeltaTime / TimelimitSetTime;   // 슬로우 모션 보정
    else
        timeSlider.value -= Time.deltaTime / TimelimitSetTime;

    if (timeSlider.value <= 0f)
    {
        CMTimeOverImage();   // → player.stateMachine.ChangeState(deadStartState)
        timeSlider.gameObject.SetActive(false);
    }
}
```

### 2-2. 글리치 깜빡임 UI (코루틴)

원작 HUD처럼 지직거리는 느낌을 내려고 UI 요소마다 **시작 지연, 깜빡임 횟수(랜덤 3~7회), 휴식 시간**을 다르게 준 코루틴을 동시에 돌립니다.

```csharp
IEnumerator BlinkSprite(float _startTime, float _midleTime, int _num)
{
    Image img = UIGameObject[_num].GetComponent<Image>();
    yield return new WaitForSeconds(_startTime);          // 요소별 시작 시점 분산
    while (true)
    {
        int maxi = Random.Range(3, 8);                     // 깜빡임 횟수 랜덤
        for (int i = 0; i < maxi; i++)
        {
            for (float a = 1f; a > 0f; a -= 0.1f * darkSpeed) { img.color = new Color(1,1,1,a); yield return null; }
            for (float a = 0f; a < 1f; a += 0.04f * darkSpeed){ img.color = new Color(1,1,1,a); yield return null; }
        }
        yield return new WaitForSeconds(_midleTime);       // 다음 글리치까지 대기
    }
}
```

### 2-3. 레이저 트랩 & 스위치 (`CMShotLaser`, `LaserSwitch`)

```mermaid
flowchart LR
    ST[Start: 레이저 조각 N개<br/>미리 생성] --> SH[조각마다 코루틴<br/>2 FixedUpdate 간격으로 발사]
    SH --> MV[아래로 이동]
    MV -->|바닥 도달| RE[발사 위치로 되돌려 재사용]
    RE --> MV
    SW[LaserSwitch<br/>근처에서 Space] -->|isLaserStop 토글| SH
    MV -->|Player 충돌| HIT[히트 레이저 연출<br/>폭 축소 + 색 변화 후 제거]
```

레이저 조각을 매번 `Instantiate/Destroy` 하지 않고, **시작할 때 N개를 만들어 위치만 되돌려 재사용**합니다(오브젝트 풀링 방식).

```csharp
private void Start()
{
    cmLaserList = new GameObject[laserNum];
    for (int i = 0; i < laserNum; i++)
    {
        cmLaserList[i] = Instantiate(cmLaser, transform);
        cmLaserList[i].transform.localScale = laserScale;
    }
    StartCoroutine(ShotE());          // 조각별 발사 시점을 엇갈리게 시작
}

IEnumerator ShotNReturn(GameObject laser)
{
    float yPos = laser.transform.position.y;
    while (true)
    {
        laser.GetComponent<SpriteRenderer>().enabled = !isLaserStop;   // 스위치로 On/Off
        yield return new WaitForFixedUpdate();
        yPos = (yPos < yReturn)
             ? shotPos.position.y + 1f                                 // 바닥 도달 → 재사용
             : yPos - Time.deltaTime * laserMoveSpeed;
        laser.transform.position = new Vector2(shotPos.position.x, yPos);
    }
}
```

### 2-4. 2D 조명 연출 (`LightBlink` → `BGLGreen`)

URP `Light2D`로 어두운 배경에 붉은 경고등 점멸과 초록 조명의 원·상하 이동 패턴을 만들었습니다.
`LightBlink`를 **상속**해서 패턴만 바꾼 `BGLGreen`을 만들었고, 시작 각도와 속도에 랜덤값을 줘서 같은 조명끼리도 움직임이 겹치지 않게 했습니다.

```csharp
public class BGLGreen : LightBlink
{
    protected override void Start() { StartCoroutine(StartTimeSeting()); }

    IEnumerator StartTimeSeting()
    {
        yield return new WaitForSeconds(FRandom());   // 조명별 시작 시점 분산
        currentAngle = FRandom(currentAngle);
        divAngle = FRandom(20f, 61f);
        SelectC();                                    // 0: 원형 시작, 1: 상하, 2: 원형
    }
}
```

### 2-5. 스테이지 전환 (`CMSceneManager`, `CMUIManager`)

- 타이틀에서 시작을 누르면 타이틀 UI가 **점점 빨라지며 위로 올라가고** 동시에 화면이 페이드 아웃된 뒤 `Stage1`을 로드합니다.
- `CMUIManager`가 `WG_StageManager.EnemyAllDead()`를 확인해서 적을 모두 처치하면 Next Stage 아이콘을 띄웁니다.

---

## 문제 해결 사례

### 1. 슬로우 모션을 쓰면 제한 시간이 늘어남
- **문제**: 슬로우 모션(`Time.timeScale` 감소) 중에는 `deltaTime`도 작아져서 타이머가 느리게 줄었습니다. 슬로우 모션만 계속 쓰면 시간이 거의 줄지 않았습니다.
- **해결**: 슬로우 모션 중에는 `Time.unscaledDeltaTime`으로 타이머를 줄이도록 나눴습니다. 배터리 게이지도 같은 기준으로 계산합니다.
- **결과**: 원작처럼 슬로우 모션을 써도 제한 시간은 실제 시간대로 흐릅니다.

### 2. 레이저를 계속 생성·삭제하는 부담
- **문제**: 레이저 조각을 쏠 때마다 `Instantiate`, 사라질 때마다 `Destroy` 하면 생성과 GC 부담이 생깁니다.
- **해결**: 시작할 때 조각 N개를 미리 만들고, 바닥에 닿으면 **발사 위치로 되돌려 재사용**하게 했습니다. 스위치로 끌 때도 삭제하지 않고 `SpriteRenderer`만 끕니다.

### 3. 같은 조명이 똑같이 움직여서 어색함
- **문제**: 같은 프리팹 조명을 여러 개 배치하면 모두 같은 타이밍과 경로로 움직였습니다.
- **해결**: `LightBlink`를 상속한 `BGLGreen`에서 시작 지연, 시작 각도, 속도를 랜덤으로 줬습니다. UI 깜빡임도 요소마다 시작 시점과 깜빡임 횟수를 랜덤으로 줬습니다.

### 4. 3명이 3주 동안 한 프로젝트를 동시에 작업
- **위험**: 이전 팀 프로젝트(슈팅 게임)에서 GitHub 머지 충돌로 시간을 많이 잃었습니다.
- **대응**: 시작부터 폴더와 접두사(`CM`, `WG`, `SH`)로 담당 영역을 나누고, 다른 사람 코드는 싱글톤 매니저(`WG_PlayerManager`, `WG_StageManager`, `CMUIManager`)를 통해서만 접근하도록 정했습니다. 충돌이 날 만한 변경은 미리 논의했습니다.
- **결과**: 기능 통합 과정의 충돌을 크게 줄일 수 있었습니다.

## 앞으로 개선할 점
- `Update`에서 매 프레임 다른 매니저 상태를 확인하는 부분(`EnemyAllDead`, `isDead`)을 이벤트 방식으로 바꾸기
- 깜빡임 코루틴의 중복 코드를 하나의 공통 함수로 합치기
- 레이저 재사용 구조를 공용 `ObjectPool`로 일반화하기
