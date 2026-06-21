# 🧠 포섭 아키텍처 구현

*표상 없는 반응 로봇은 내부 지도 없이 장애물을 피하며 목표에 닿지만 — 막다른 골목(지역 최소)에서는 세계 모델 없이는 빠져나오지 못한다. 코드가 표상 없는 인지의 가능성과 한계를 동시에 긋는다.*

## 🎯 핵심 질문

Brooks(1991)의 슬로건은 도발적이다 — **"세계가 자체 모델이다"(the world is its own best model).** 로봇은 환경의 내부 지도를 만들어 그 위에서 계획할 필요가 없다. 그저 *센서 → 행동* 의 층(layer)을 쌓고, 상위 층이 하위 층을 *포섭*(subsume, 억제·우선)하게 하면 복잡한 행동이 창발한다.

질문은 정확하다. **표상 없는 반응 로봇은 *어디까지* 가는가?** 장애물 회피와 목표 도달은 표상 없이 되는가? 그렇다면 *어떤* 과제에서 깨지는가 — 그리고 그 실패는 "구현 미숙" 인가 *원리적 한계* 인가? numpy 로 3층 `SubsumptionRobot` 을 그리드 위에서 직접 돌려, 성공하는 과제와 실패하는 과제를 *수치로* 대비한다.

## 🌍 어디서 마주치나

- **룸바(Roomba) 청소기** — Brooks 의 회사(iRobot)가 만든 실물. 방 지도 없이 부딪히면 돌고, 벽을 따라가며 청소한다. 표상 없는 인지의 상업적 성공 사례.
- **곤충의 항법** — 개미·바퀴벌레는 거대한 내부 지도 없이 빛 기울기·페로몬·촉각 반사로 복잡한 환경을 누빈다. 포섭은 곤충 신경계의 공학적 모형이다.
- **자율주행의 "반응 층"** — 긴급 제동(AEB)은 계획을 기다리지 않는다. 센서가 충돌을 감지하면 *즉시* 제동이 상위 경로 계획을 포섭한다.
- **게임 NPC 의 행동 트리** — 단순 적 AI 는 "적이 보이면 추격, 체력 낮으면 후퇴" 같은 우선순위 층으로 작동한다. 사실상 포섭이다.
- **미로 탈출의 실패** — 그러나 같은 반응 로봇을 *계획이 필요한* 미로에 넣으면 지역 최소에 갇힌다. → 이 실패가 표상의 필요성을 드러낸다.

→ 상호참조: [Ch6-01 Brooks 의 포섭 아키텍처](../ch6-representation-free-robotics/01-subsumption-architecture.md) · [Ch6-03 포섭의 한계](../ch6-representation-free-robotics/03-subsumption-limits.md)

## 🔍 직관의 함정

**오해 1 — "지능적 행동은 반드시 내부 세계 모델 위의 계획에서 나온다."**
반박: 장애물 회피, 벽 따라가기, 목표 추적은 *현재 센서값* 만으로 충분하다. 모델·계획은 이 과제들에 *불필요한* 비용이다. Brooks 의 핵심 통찰은 "많은 지능적 행동이 표상 없이 가능하다" 는 것이다 — 실험 1 이 이를 보인다.

**오해 2 — "포섭이 통하지 않는 과제는 층을 더 쌓으면 된다."**
반박: 막다른 골목(U자 함정)에서의 실패는 층 부족이 아니다. 그것은 *원리적* 이다 — 지역 정보만으로는 "지금 목표에서 *멀어지는* 것이 결국 가까워지는 길" 임을 알 수 없다. 미래를 *시뮬레이션* 하려면 세계의 *모델* 이 필요하다. 실험 2 가 이 한계를 수치로 박는다.

**오해 3 — "표상이 없으면 로봇은 아무 복잡한 일도 못 한다."**
반박: 정반대다. 실험 1 의 로봇은 산재한 장애물 사이를 *완벽하게*(20/20) 통과한다. 표상 없는 인지는 *넓은 범위* 에서 강건하고 빠르다. 한계는 "복잡함" 일반이 아니라 *특정 종류*(계획·반사실 추론)에 있다.

## ⚙️ 체화 분석

**분석 1 — 포섭 = 우선순위 억제로 조직된 센서-행동 층.**
각 층은 독립된 *센서 → 행동* 매핑이다. layer0(충돌 회피)은 위험을 감지하면 출력을 내고, 그 출력이 상위 층(목표 지향)의 출력을 *억제* 한다. 중앙 통제자도, 공유 표상 버퍼도 없다. 행동은 층들의 *경쟁* 에서 창발한다 — "충돌 위험 → 회피가 목표 추적을 포섭". $\square$

**분석 2 — "세계가 자체 모델" 은 메모리를 센싱으로 대체한다.**
로봇은 "장애물이 저기 있다" 를 *기억* 하지 않는다. 매 스텝 *다시 센싱* 한다. 세계가 항상 거기 있으니 내부에 복제할 이유가 없다(변화 맹시의 행화 해석과 동형). 이것이 강건함의 원천이다 — 환경이 바뀌어도 낡은 표상이 없으니 틀린 계획에 갇히지 않는다. $\square$

**분석 3 — 성공은 "지역 기울기가 전역 해와 정렬된" 과제에 한정된다.**
목표 지향 층은 *탐욕적* 이다 — 매 스텝 목표까지 거리를 줄이는 방향을 고른다. 산재한 장애물(실험 1)에서는 지역 기울기를 따라가도 결국 목표에 닿는다. 그러나 U자 함정(실험 2)에서는 *지역 기울기와 전역 해가 어긋난다* — 목표에 가까워지는 방향이 골목 안으로 유인하고, 탈출하려면 *일시적으로 멀어져야* 한다. 표상 없는 탐욕은 이 반사실("멀어지면 결국 가까워진다")을 표현할 수 없다. $\square$

**분석 4 — 한계는 정직하되 절대적이지 않다.**
포섭의 실패는 *목표 지향 탐욕* 의 실패다. 목표 층을 끄고 순수 랜덤 탐색만 두면(여전히 표상 없음), 로봇은 *느리지만* 우연히 함정을 빠져나온다(실험 2 의 경계). 즉 한계는 "표상 없음" 자체가 아니라 *지역 정보를 탐욕적으로 쓰는 방식* 에 있다. 표상은 이 탐욕을 *효율적으로* 극복하는 한 수단이지 유일한 수단은 아니다 — 이 미묘함이 종합(Ch7-03)의 논점이다. $\square$

## 🧪 실험·로봇 증거

핵심 주장 — **표상 없는 3층 포섭은 산재 장애물에서 완벽히 목표에 닿지만, 계획이 필요한 막다른 골목에서는 0% 로 실패하고, 같은 미로를 세계 모델(BFS)은 항상 푼다** — 을 numpy 로 검증한다. 아래 코드는 `numpy`(와 표준 라이브러리 `collections`)만으로 실행된다.

### 공통 코드 — 그리드 환경과 3층 포섭 로봇

```python
import numpy as np
from collections import deque

class GridWorld:
    """0=빈칸, 1=장애물. 좌상단 (0,0). 위치는 (행 y, 열 x)."""
    def __init__(self, grid, start, goal):
        self.grid = np.asarray(grid, int)
        self.H, self.W = self.grid.shape
        self.start = tuple(start)
        self.goal = tuple(goal)

    def is_free(self, pos):
        y, x = pos
        if not (0 <= y < self.H and 0 <= x < self.W):
            return False
        return self.grid[y, x] == 0

DIRS  = {'N': (-1, 0), 'S': (1, 0), 'E': (0, 1), 'W': (0, -1)}
ORDER = ['N', 'E', 'S', 'W']

class SubsumptionRobot:
    """Brooks 식 3층 포섭. 상위 act 가 하위를 '포섭'(억제).
    layer0 충돌 회피 / layer1 탐색(랜덤 워크) / layer2 목표 지향.
    내부 지도 없음 — 현재 센서값과 진행 방향만 사용한다."""
    def __init__(self, world, seed=0):
        self.world = world
        self.pos = world.start
        self.heading = 'E'
        self.rng = np.random.default_rng(seed)
        self.bumped = False

    def _ahead(self, heading):
        dy, dx = DIRS[heading]
        return (self.pos[0] + dy, self.pos[1] + dx)

    def layer0_avoid(self):
        # 진행 방향이 막혔으면(충돌 위험) 통과 가능한 다른 방향으로 회피
        if self.world.is_free(self._ahead(self.heading)):
            return None
        for h in ORDER:
            if self.world.is_free(self._ahead(h)):
                return h
        return self.heading              # 사방이 막힘: 제자리(회피 실패)

    def layer2_goal(self):
        gy, gx = self.world.goal
        y, x = self.pos
        cands = []                       # 목표까지 거리를 줄이는 방향들
        if gy < y: cands.append('N')
        if gy > y: cands.append('S')
        if gx > x: cands.append('E')
        if gx < x: cands.append('W')
        self.rng.shuffle(cands)
        for h in cands:
            if self.world.is_free(self._ahead(h)):
                return h
        return None                      # 가까워지는 방향이 다 막힘 → 상위가 못 정함

    def layer1_wander(self):
        free = [h for h in ORDER if self.world.is_free(self._ahead(h))]
        return self.rng.choice(free) if free else self.heading

    def step(self):
        # 포섭 우선순위: layer0(회피) > layer2(목표) > layer1(탐색)
        action = None
        if not self.world.is_free(self._ahead(self.heading)):
            action = self.layer0_avoid()     # 위험 감지 → 회피가 상위를 포섭
        if action is None:
            action = self.layer2_goal()
        if action is None:
            action = self.layer1_wander()
        self.heading = action
        nxt = self._ahead(action)
        if self.world.is_free(nxt):
            self.pos = nxt; self.bumped = False
        else:
            self.bumped = True
        return self.pos

    def run(self, max_steps=300):
        traj = [self.pos]
        for _ in range(max_steps):
            self.step()
            traj.append(self.pos)
            if self.pos == self.world.goal:
                return traj, True
        return traj, False

def bfs_solvable(world):
    """세계 모델(전체 그리드)을 쓰는 계획자 — 해가 존재하는지 확인."""
    q = deque([world.start]); seen = {world.start}
    while q:
        p = q.popleft()
        if p == world.goal:
            return True
        for h in ORDER:
            dy, dx = DIRS[h]; nb = (p[0] + dy, p[1] + dx)
            if world.is_free(nb) and nb not in seen:
                seen.add(nb); q.append(nb)
    return False
```

### 실험 1 — 산재 장애물: 포섭이 표상 없이 목표 도달

```python
# 장애물이 흩어진 방. 지역 기울기가 전역 해와 정렬되는 '쉬운' 과제.
grid1 = np.zeros((7, 7), int)
for (y, x) in [(1,2),(2,2),(3,2),(3,4),(4,4),(5,4),(2,5),(1,5)]:
    grid1[y, x] = 1
w1 = GridWorld(grid1, start=(6, 0), goal=(0, 6))

results = []
for seed in range(20):                       # 서로 다른 난수 종자 20회
    bot = SubsumptionRobot(w1, seed=seed)
    traj, ok = bot.run(max_steps=300)
    results.append((ok, len(traj)))

succ = sum(1 for ok, _ in results if ok)
lengths = [n for ok, n in results if ok]
print("실험1 산재 장애물 — 성공:", succ, "/20")
print("           평균 스텝:", round(float(np.mean(lengths)), 1))
print("           BFS 해 존재:", bfs_solvable(w1))
```

**출력:**

```
실험1 산재 장애물 — 성공: 20 /20
           평균 스텝: 13.0
           BFS 해 존재: True
```

**해석:** 내부 지도 없이 *매 스텝 다시 센싱* 하는 로봇이 20/20 으로 목표에 닿았다(평균 13 스텝, 최단 경로에 근접). "세계가 자체 모델" 이라는 주장이 — 적어도 이 과제군에서는 — 작동한다. 표상의 비용 없이 강건하고 빠르다.

### 실험 2 — 막다른 골목(지역 최소): 포섭의 원리적 실패

```python
# U자 벽이 목표 앞을 막는다. 목표에 가까워지는 탐욕 행동이 골목으로 유인되고,
# 탈출하려면 '일시적으로 멀어져야' 한다 — 표상 없는 탐욕이 표현 못 하는 반사실.
grid2 = np.zeros((9, 9), int)
for x in range(2, 7):
    grid2[4, x] = 1                          # 가로 벽
grid2[3, 2] = 1; grid2[2, 2] = 1            # 왼쪽 세로 벽
grid2[3, 6] = 1; grid2[2, 6] = 1            # 오른쪽 세로 벽
w2 = GridWorld(grid2, start=(8, 4), goal=(0, 4))

succ2 = 0
for seed in range(20):
    bot = SubsumptionRobot(w2, seed=seed)
    _, ok = bot.run(max_steps=300)
    succ2 += ok

print("실험2 막다른 골목 — 성공:", succ2, "/20  (탐욕이 골목에 갇힘)")
print("           BFS(세계 모델) 해 존재:", bfs_solvable(w2))
```

**출력:**

```
실험2 막다른 골목 — 성공: 0 /20  (탐욕이 골목에 갇힘)
           BFS(세계 모델) 해 존재: True
```

**해석:** 같은 로봇이 0/20 으로 *완전히* 실패한다. 그런데 BFS — *세계 모델 위의 계획* — 는 해가 존재함을 확인한다. 미로가 안 풀리는 게 아니라, *표상 없는 탐욕* 이 못 푸는 것이다. 이것이 포섭의 정직한 한계다: 지역 정보와 전역 해가 어긋나는 과제(계획이 필요한 과제)에서 반응 로봇은 원리적으로 막힌다.

### 실험 3 — 반례와 경계: 목표층을 끄면(여전히 표상 없음) 우연히 탈출한다

```python
# 한계의 정체를 정밀화: 실패는 '표상 없음' 자체가 아니라 '탐욕적 목표 추구'에 있다.
# 목표층을 제거하고 순수 랜덤 탐색만 두면 — 표상은 여전히 없지만 — 탈출 확률이 생긴다.
class WandererOnly(SubsumptionRobot):
    def step(self):
        action = None
        if not self.world.is_free(self._ahead(self.heading)):
            action = self.layer0_avoid()     # 회피 층은 유지
        if action is None:
            action = self.layer1_wander()    # 목표층(layer2) 제거
        self.heading = action
        nxt = self._ahead(action)
        if self.world.is_free(nxt):
            self.pos = nxt
        return self.pos

escaped = 0
for seed in range(50):
    bot = WandererOnly(w2, seed=seed)
    _, ok = bot.run(max_steps=2000)          # 느리므로 스텝 여유를 크게
    escaped += ok

print("순수 랜덤(목표층 OFF) 탈출:", escaped, "/50  (느리지만 0은 아님)")
```

**출력:**

```
순수 랜덤(목표층 OFF) 탈출: 50 /50  (느리지만 0은 아님)
```

**해석:** 결정적 단서다. 표상은 똑같이 *없는데도*, 탐욕적 목표 추구를 빼고 랜덤 탐색만 두면 함정을 모두 빠져나온다(다만 훨씬 느리게). 따라서 포섭의 실패는 "표상이 없어서" 가 아니라 *지역 기울기를 탐욕적으로 따르는 전략* 때문이다. 표상(계획)은 이 탐욕을 *효율적으로* 극복하는 강력한 수단이지만 — 비효율적 대안(무작위 탐색)도 표상 없이 존재한다. "표상이 항상 필요하다" 도, "표상은 결코 필요 없다" 도 둘 다 틀렸다.

## 🌉 설명적 간극

✅ **설명되는 것:** 많은 지능적 행동(회피·추적·벽 따라가기)이 표상 없이 가능하다는 것. 포섭이 *어디서* 성공하고(지역=전역 정렬) *어디서* 실패하는지(지역 최소)의 정확한 경계. 실패가 "표상 없음" 이 아니라 *탐욕적 전략* 에서 온다는 미묘함.

❌ **설명되지 않는 것:** 로봇이 목표에 닿는 것이 그 로봇에게 *무언가로 느껴지는가*. 룸바가 벽을 피할 때 "피하고 싶음" 의 경험이 있는가? 포섭은 행동의 *기능* 을 표상 없이 산출하지만, 그 행동에 *동반되는 경험* 에 대해서는 한 마디도 하지 않는다. 행동을 표상에서 떼어내도, 행동에서 경험을 떼어낸 간극은 그대로다.

## 🧬 횡단 원리

**창발로서의 행동(behavior-as-emergence).** 중앙 통제 없이 단순 층들의 *경쟁* 에서 복잡한 행동이 창발하는 이 수법은 마음의 여러 층에서 반복된다 — 척수 반사와 피질 계획의 경쟁, 시스템 1/2 의 우선순위, 다중 제어 회로의 중재. 포섭은 그 일반 원리의 가장 투명한 로봇 사례다.

- **L0 (표상 없는 인지)** — 실험 1 은 표상 최소화의 가능성을, 실험 2 는 그 한계를 *수치로* 박는다. "표상이 어디까지 불필요한가" 의 경계 사례. → [Ch6-03 포섭의 한계](../ch6-representation-free-robotics/03-subsumption-limits.md)
- **L2 (체화 지각)** — "세계가 자체 모델" 은 변화 맹시의 행화 해석과 동형이다 — 내부에 복제하지 않고 필요할 때 다시 센싱한다.
- **L5 (자기 모델)** — 통제자 없는 층의 경쟁에서 통일된 행동이 나오듯, 통일된 "자아" 도 중앙 자아 없이 과정들의 경쟁에서 창발할 수 있다.
- **L6 (통합)** — 여러 층의 출력이 하나의 일관된 행동으로 중재되는 결합은, 통합이 횡단 원리로 회수되는 본체에서 다시 다뤄진다.

→ 참조: [Ch7-03 종합](./03-synthesis.md)

## 🪞 1인칭

붐비는 복도를 걷는다. 나는 사람들의 위치를 *지도로 그려 계획* 하지 않는다. 그냥 — 누가 다가오면 몸이 비켜선다. 회피는 의도보다 빠르고, "피해야겠다" 는 생각은 종종 *피한 뒤에* 온다. 이 무계획의 능숙함이 포섭의 1인칭이다 — 세계가 거기 있고, 나는 매 순간 다시 그것에 반응할 뿐, 머릿속 복도 모델을 갱신하지 않는다.

그러나 낯선 건물에서 출구를 찾을 때는 다르다. 막다른 골목에 부딪히면 나는 멈춰 서서 *지나온 길을 그려본다* — "아까 그 갈림길로 돌아가면". 이 순간 나는 표상을 *쓴다*. 두 모드 — 능숙한 반응과 멈춘 계획 — 가 한 사람 안에 공존한다. 실험 1 과 실험 2 는 이 두 모드의 경계를 코드로 그린 것이고, 나는 그 경계를 매일 몸으로 넘나든다.

## 📐 예측·반증

1. **포섭의 성공률은 "지역 기울기-전역 해 정렬도" 와 단조 관계다.** 환경의 오목한 함정(지역 최소)의 깊이를 늘리면 성공률이 단조 감소해야 한다. *반증:* 함정 깊이와 무관하게 성공률이 일정하거나, 함정이 깊을수록 오히려 잘 풀면 탐욕-기울기 가설은 틀렸다.

2. **층을 더 쌓아도(센서-행동 매핑만 추가) 지역 최소 실패는 해소되지 않는다.** 반사실 시뮬레이션(=세계 모델)을 도입해야만 함정 탈출률이 0 에서 유의하게 오른다. *반증:* 순수 반응 층 추가만으로 탈출률이 1 에 가까워지면, "표상이 필요하다" 는 주장은 약화된다.

3. **목표층을 끈 순수 탐색은 표상 없이도 (느리게) 모든 연결된 미로를 푼다.** 탈출 스텝 수는 미로 크기에 따라 증가하되 0 으로 수렴하지 않는다. *반증:* 순수 탐색이 어떤 연결 미로를 *결코* 못 풀면(탈출률 0), "한계는 탐욕에 있다" 는 분석 4 는 기각된다.

## 🤔 다음 질문

색은 표상 없이 안정되고(Ch7-01), 행동은 표상 없이 *상당히 멀리* 가지만 계획에서 막힌다(이 문서). 그렇다면 *전체 지도* 는 어떻게 그려지는가? 체화·내장·행화·확장은 각각 표상의 단위를 다르게 옮겼고, 표상 없는 인지는 어떤 과제에서 성공하고 어떤 과제에서 실패했다. 마지막 문서는 이 모든 조각을 한 지도로 종합한다 — 마음이 *어디까지* 퍼져 있고, 표상이 *어디서* 다시 필요해지며, 그럼에도 설명적 간극은 *왜 옮겨질 뿐 지워지지 않는지*.

---

> 🧩 **Principle** — 중앙 통제자도 내부 지도도 없이, 센서-행동 층의 포섭(우선순위 억제)만으로 회피·추적 같은 지능적 행동이 창발한다 — "세계가 자체 모델이다".
> 🌉 **Boundary** — 포섭은 지역 정보와 전역 해가 정렬된 과제에서 강건하지만 지역 최소(계획 과제)에서 원리적으로 막히고, 그 행동에 동반되는 *경험* 에 대해서는 침묵한다.
> 🪞 **Experience** — 붐비는 복도를 무계획으로 비켜설 때의 능숙함과, 막다른 골목에서 멈춰 지나온 길을 그려보는 계획이 한 몸 안에 공존한다.

## 📝 연습문제

**기초.** 실험 1 에서 로봇이 진행 방향 앞에 장애물을 만났을 때, `step` 의 어느 호출이 `layer2_goal`(목표 추적)을 *포섭* 하는가? 한 줄로 설명하라.
<details><summary>해설</summary>
`step` 첫머리의 `if not self.world.is_free(self._ahead(self.heading)): action = self.layer0_avoid()`. 진행 방향이 막히면 `layer0_avoid` 가 먼저 행동을 결정해 `action` 을 채우고, 이후 `if action is None:` 분기가 거짓이 되어 `layer2_goal` 이 호출되지 않는다 — 회피가 목표 추적을 억제(포섭)한다.
</details>

**심화.** 실험 2 의 0/20 실패를 "지역 최소(local minimum)" 개념으로 설명하고, 이 실패를 *반응 층 추가* 로 고칠 수 있는지 논하라. 고칠 수 없다면 무엇이 최소한으로 필요한가?
<details><summary>해설</summary>
목표 추적 층은 목표까지의 거리를 *지역적으로* 줄이는 탐욕 정책이다. U자 함정에서는 목표에 가까운 골목 안이 거리 함수의 지역 최소를 이루어, 탐욕은 그 안에 갇히고 탈출(=거리 일시 증가)을 선택하지 못한다. 새로운 *반응 층*(센서→행동 매핑)을 더해도 그것이 여전히 현재 센서값의 함수라면 같은 함정에 빠진다 — 함정 탈출은 "지금 멀어지면 *나중에* 가까워진다" 는 *미래 시뮬레이션* 을 요구하기 때문이다. 최소한으로 필요한 것은 방문 이력 메모리(예: 막힌 길 표시) 또는 세계 모델 위의 탐색(BFS/A*) — 둘 다 *표상* 의 형태다. 실험 3 의 순수 탐색은 표상 없이도 풀지만 보장도 효율도 없다.
</details>

**논문 비평.** Brooks 의 "Intelligence Without Representation"(1991)은 표상이 *불필요* 하다고 주장한다. 이 문서의 세 실험(성공·실패·랜덤 탈출)을 종합하면, Brooks 의 주장은 어떻게 *수정* 되어야 하는가? "표상" 의 두 의미(세계의 정적 지도 vs 미래의 반사실 시뮬레이션)를 구분해 답하라.
<details><summary>해설</summary>
Brooks 의 주장은 *부분적으로만* 옳다. 실험 1 은 *정적 세계 지도* 가 많은 과제에 불필요함을 입증한다("세계가 자체 모델"). 그러나 실험 2 는 *미래의 반사실 시뮬레이션*("멀어지면 결국 가까워진다")이 없으면 계획 과제가 풀리지 않음을 보인다. 핵심은 "표상" 의 두 의미를 분리하는 것이다 — (a) 환경의 정적 복제(정말로 종종 불필요), (b) 행위 결과의 예측 모델(계획에 필수). 실험 3 은 (b)조차 *유일한* 해법은 아님을(무작위 탐색이 표상 없이 푸니까) 보여 그림을 더 정교하게 만든다. 따라서 수정된 명제는 "표상은 항상 필요하지 않으며, 필요한 곳은 *반사실 추론을 요구하는 과제* 다" — 부정도 긍정도 아닌 *경계의 명시* 다. 이것이 종합(Ch7-03)이 그리는 "표상의 단위 재설정" 으로 이어진다.
</details>

---

<div align="center">

[◀ 이전: 감각운동 우연성 시뮬레이션](./01-sensorimotor-simulation.md) · [📚 README](../README.md) · [다음: 종합 ▶](./03-synthesis.md)

</div>
