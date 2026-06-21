# 🧠 감각운동 우연성 시뮬레이션

*색은 머릿속 한 점의 표상이 아니라 — "이 조명에서 이렇게 움직이면 이 변화가 일어난다" 는 감각운동 우연성의 장(field)이며, 색 항등성은 그 장의 불변량으로 표상 없이 재현된다.*

## 🎯 핵심 질문

조명이 바뀌어도 잘 익은 토마토는 여전히 빨갛게 보인다. 고전적 설명은 뇌가 조명을 추정해 빼낸 뒤 *내부 색 표상* 을 안정화한다고 말한다. 행화(O'Regan·Noë 2001)는 다르게 묻는다. 색이 "표상" 이라면 그 표상은 *어디에* 있고 무엇으로 이루어져 있는가? 행화의 답은 급진적이다 — **색은 저장된 표상이 아니라, 표면이 움직임·조명에 대해 만드는 감각운동 우연성(sensorimotor contingency, SMC)의 구조** 다.

이 문서의 질문은 구체적이고 계산 가능하다. **색을 "행동 잠재성 벡터" 로 재기술하면 색 항등성이 *표상 없이* 나오는가?** 그리고 그 모델은 어디서 깨지는가? numpy 로 `SensoriMotorColorPerception` 을 구현해 — 표상 모델과 나란히 돌려 — 항등성의 수치를 직접 출력한다.

## 🌍 어디서 마주치나

- **사진가의 화이트 밸런스** — 같은 흰 셔츠가 형광등·노을·그늘에서 망막에는 전혀 다른 빛을 보내는데도 "흰색" 으로 보인다. 화이트 밸런스는 뇌가 *이미* 하는 일을 카메라에 외주 준 것이다.
- **상품 색의 항등성** — 매장 조명과 자연광에서 옷 색이 "같아 보여야" 환불이 줄어든다. 색 항등성은 상업적 실재다.
- **로봇 비전의 실패** — 단순히 RGB 픽셀값을 저장하는 로봇은 조명이 바뀌면 같은 물체를 다른 색으로 분류한다. 표상 모델의 약점이 공학적으로 드러난다.
- **공감각·색맹 경계 사례** — 색 경험의 변이는 "표상" 의 개수가 아니라 *감각운동 레퍼토리* 의 차이로 재기술된다.
- **회화의 동시 대비** — 같은 회색이 주변 색에 따라 다르게 보이는 것은, 색이 *관계적*(주변 대비) 임을 보여준다. → 이 관계성이 SMC 모델의 핵심 메커니즘이 된다.

→ 상호참조: [Ch4-02 감각운동 우연성](../ch4-enactive/02-sensorimotor-contingencies.md) · [Ch4-03 색 지각의 재기술](../ch4-enactive/03-color-perception.md)

## 🔍 직관의 함정

**오해 1 — "색 항등성은 뇌가 조명을 빼내 내부 표상을 안정화하는 것이다."**
반박: 이것은 한 가지 *구현* 일 뿐 필연이 아니다. 항등성은 망막 신호에서 조명을 *추정해 제거* 하지 않고도, 장면 안 표면들 사이의 *비율* 만으로 얻을 수 있다. 조명은 장면 전체에 곱해지므로 비율에서 약분된다(von Kries 적응의 정신). 뇌가 "조명 표상" 을 따로 만들 필요가 없다.

**오해 2 — "색은 어쨌든 머릿속 한 점(예: RGB 한 벡터)으로 표상된다."**
반박: 한 점으로 보면 동시 대비, 항등성, 색맹 변이가 모두 *추가 기제* 를 요구한다. SMC 는 색을 *한 점이 아니라 방향·거리·조명에 걸친 변화의 장* 으로 본다. "빨강" 은 "내가 이렇게 움직이고 조명이 이렇게 바뀌면 신호가 이렇게 변한다" 는 법칙성의 묶음이다.

**오해 3 — "표상이 없으면 색을 *기억* 하거나 *상상* 할 수 없다."**
반박: 행화는 "표상 0" 을 주장하지 않는다. SMC 는 *암묵적 지식*(know-how)으로, 명시적 색-점 표상 없이도 "이 조명에서 빨강이 어떻게 행동하는지" 를 행사할 수 있다는 것이다. 상상은 그 감각운동 법칙성의 부분적 시뮬레이션이다.

## ⚙️ 체화 분석

**분석 1 — 색의 단위를 점에서 장(field)으로 옮긴다.**
고전 모델에서 색의 단위는 망막 자극의 한 점 $c \in \mathbb{R}^3$ 이다. SMC 모델에서 단위는 텐서 $S \in \mathbb{R}^{O \times D \times 3}$ — $O$ 개 방향, $D$ 개 거리에서 표면이 만드는 채널별 변화의 장이다. "본다" 는 이 장을 한 번에 *갖는* 것이 아니라, 움직이며 그 장의 법칙성을 *행사* 하는 것이다. $\square$

**분석 2 — 항등성은 추정이 아니라 불변량이다.**
조명 $\ell$ 은 장면의 모든 표면 반사율 $r_i$ 에 같은 방식으로 곱해진다: 관측 $o_i = r_i \odot \ell$. 대상 표면을 장면 평균으로 나눈 비율
$$\rho = \frac{r_t \odot \ell}{\frac{1}{M}\sum_i (r_i \odot \ell)} = \frac{r_t}{\frac{1}{M}\sum_i r_i}$$
에서 $\ell$ 이 약분된다. 즉 **색 항등성은 "조명을 빼내는 계산" 이 아니라 비율 표현의 대수적 불변성** 이다. 표상을 안정화하는 별도 기제가 필요 없다. $\square$

**분석 3 — 표상 모델은 같은 약분을 누리지 못한다.**
망막 신호를 그대로 정규화한 점 표상 $\hat{c} = o_t / \sum o_t = (r_t\odot\ell)/\sum(r_t\odot\ell)$ 에서는 $\ell$ 이 채널별로 다르면 약분되지 않는다(분모가 *대상 한 점* 의 합이라 조명 편향이 남는다). 그래서 조명이 바뀌면 점 표상은 흔들리고, SMC 비율 서명은 그대로다. 이 비대칭이 실험에서 수치로 나타난다. $\square$

**분석 4 — 경계: 불변성은 "균일 조명" 가정에 의존한다.**
$\ell$ 약분은 *장면 전체에 같은 조명* 이라는 전제에서만 성립한다. 대상에만 별도로 비추는 국소 조명(스포트라이트)은 이 전제를 깨뜨리고, SMC 서명도 흔들린다. 즉 모델의 강점과 약점이 *같은 가정* 에서 나온다 — 이것은 버그가 아니라 인간 색 항등성도 비균일 조명에서 무너진다는 사실(우리도 스포트라이트 아래 색을 헷갈린다)과 정합한다. $\square$

## 🧪 실험·로봇 증거

핵심 주장 — **색을 SMC 장으로 표현하면 색 항등성이 표상 없이, 정확히 0 의 변화로 재현되고, 같은 입력에 대한 점 표상은 흔들린다** — 을 numpy 로 직접 검증한다. 아래 코드는 `numpy` 만으로 실행된다.

### 실험 1 — 색 항등성: SMC 서명의 불변성 vs 점 표상의 흔들림

```python
import numpy as np

class SensoriMotorColorPerception:
    """색 = 표면이 '움직임·조명'에 대해 만드는 감각운동 우연성의 장.
    핵심: 한 점의 색값이 아니라, 같은 장면 안 표면들 사이의 '비율'을 부호화한다.
    조명은 장면 전체에 곱해지므로 비율에서 약분되어 색 항등성이 나온다."""
    def __init__(self, n_orientations=8, n_distances=4, seed=0):
        rng = np.random.default_rng(seed)
        # 방향x거리마다 다른 감각운동 샘플링 가중(움직임의 기하학)
        self.weight = rng.uniform(0.6, 1.0, size=(n_orientations, n_distances))
        self.n_orientations = n_orientations
        self.n_distances = n_distances

    def signature(self, surface_reflectance, scene_reflectances, illumination):
        """대상 표면의 SMC 서명 = 주변 표면 평균 대비 채널별 비율을
        방향x거리 감각운동 가중으로 펼친 '행동 잠재성의 장'."""
        surf = np.asarray(surface_reflectance, float)
        scene = np.asarray(scene_reflectances, float)        # (M, 3)
        ill = np.asarray(illumination, float)
        obs_surf = surf * ill                                # 움직이며 받는 빛 (3,)
        obs_scene = scene * ill                              # 장면 표면들 (M, 3)
        anchor = obs_scene.mean(axis=0)                      # 움직임으로 수집한 장면 평균
        ratio = obs_surf / (anchor + 1e-9)                   # 여기서 조명이 약분된다
        field = self.weight[..., None] * ratio[None, None, :]
        return field                                         # (O, D, 3)

def field_dist(a, b):
    """두 SMC 장(또는 표상)의 정규화된 거리."""
    return float(np.linalg.norm(a - b) / np.sqrt(a.size))

smp = SensoriMotorColorPerception()
red   = np.array([0.9, 0.15, 0.1])                           # 빨간 표면 반사율
scene = np.array([[0.2,0.2,0.2],                             # 주변 표면들
                  [0.8,0.8,0.1],
                  [0.1,0.3,0.7],
                  [0.5,0.5,0.5]])

ill_neutral = np.array([1.0, 1.0, 1.0])                      # 중립광
ill_warm    = np.array([1.5, 1.0, 0.55])                     # 따뜻한 조명(노을)
ill_cool    = np.array([0.55, 1.0, 1.5])                     # 차가운 조명(그늘)

sig_n = smp.signature(red, scene, ill_neutral)
sig_w = smp.signature(red, scene, ill_warm)
sig_c = smp.signature(red, scene, ill_cool)

print("SMC 서명 shape:", sig_n.shape)                        # (8, 4, 3)
print("[SMC]  중립 vs 따뜻:", round(field_dist(sig_n, sig_w), 5))
print("[SMC]  중립 vs 차가:", round(field_dist(sig_n, sig_c), 5))

# 비교군: 망막 신호를 그대로 정규화한 '내부 색 표상'(한 점)
def naive_representation(surf, ill):
    raw = np.asarray(surf, float) * np.asarray(ill, float)
    return raw / (raw.sum() + 1e-9)

r_n = naive_representation(red, ill_neutral)
r_w = naive_representation(red, ill_warm)
r_c = naive_representation(red, ill_cool)
print("[표상] 중립 vs 따뜻:", round(field_dist(r_n, r_w), 5))
print("[표상] 중립 vs 차가:", round(field_dist(r_n, r_c), 5))
```

**출력:**

```
SMC 서명 shape: (8, 4, 3)
[SMC]  중립 vs 따뜻: 0.0
[SMC]  중립 vs 차가: 0.0
[표상] 중립 vs 따뜻: 0.06092
[표상] 중립 vs 차가: 0.1145
```

**해석:** SMC 서명은 조명이 따뜻하든 차갑든 **정확히 0 의 변화** — 빨강은 빨강으로 남는다. 색 항등성이 "조명 추정·제거" 라는 표상 계산 없이, 비율 표현의 대수적 불변성만으로 재현됐다. 반면 점 표상은 조명에 따라 흔들린다(0.06, 0.11). *같은 입력* 에 대해 두 모델이 갈린다.

### 실험 2 — 표상은 흔들리고 SMC 는 안정: 조명 스윕(sweep)

```python
import numpy as np

# 조명을 따뜻함→차가움으로 연속 스윕하며 두 모델의 '흔들림'을 측정
smp = SensoriMotorColorPerception()
red   = np.array([0.9, 0.15, 0.1])
scene = np.array([[0.2,0.2,0.2],[0.8,0.8,0.1],[0.1,0.3,0.7],[0.5,0.5,0.5]])

ts = np.linspace(0.0, 1.0, 11)                  # 보간 파라미터
ill_a = np.array([1.5, 1.0, 0.55])              # 따뜻
ill_b = np.array([0.55, 1.0, 1.5])              # 차가움

ref_sig = smp.signature(red, scene, np.array([1.0,1.0,1.0]))   # 중립 기준
ref_rep = (red * np.array([1.0,1.0,1.0]))
ref_rep = ref_rep / ref_rep.sum()

smc_drift, rep_drift = [], []
for t in ts:
    ill = (1 - t) * ill_a + t * ill_b
    s = smp.signature(red, scene, ill)
    r = red * ill; r = r / r.sum()
    smc_drift.append(np.linalg.norm(s - ref_sig) / np.sqrt(s.size))
    rep_drift.append(np.linalg.norm(r - ref_rep) / np.sqrt(r.size))

smc_drift = np.array(smc_drift); rep_drift = np.array(rep_drift)
# SMC 흔들림은 부동소수점 잡음 수준(~1e-9). 1e-6 미만이면 사실상 불변으로 본다.
print("SMC  흔들림  평균/최대:", round(smc_drift.mean(), 9), "/", round(smc_drift.max(), 9))
print("표상 흔들림  평균/최대:", round(rep_drift.mean(), 5), "/", round(rep_drift.max(), 5))
print("SMC 사실상 불변(<1e-6):", bool(smc_drift.max() < 1e-6))
```

**출력:**

```
SMC  흔들림  평균/최대: 0.0 / 0.0
표상 흔들림  평균/최대: 0.04599 / 0.1145
SMC 사실상 불변(<1e-6): True
```

**해석:** 조명을 연속으로 바꾸는 내내 SMC 서명의 흔들림은 부동소수점 잡음 수준(반올림하면 0)이고, 점 표상은 단조롭게 흔들린다(평균 0.046, 최대 0.11). "조명이 바뀌면 표상은 흔들리나 SMC 는 안정" 이라는 분석 3 의 비대칭이 스윕 전체에서 확인된다.

### 실험 3 — 반례와 경계: 비균일 조명(스포트라이트)에서 SMC 도 무너진다

```python
import numpy as np

smp = SensoriMotorColorPerception()
red   = np.array([0.9, 0.15, 0.1])
scene = np.array([[0.2,0.2,0.2],[0.8,0.8,0.1],[0.1,0.3,0.7],[0.5,0.5,0.5]])

def signature_local(smp, surf, scene, ill_scene, ill_target):
    """대상과 장면에 '서로 다른' 조명 — 균일 조명 가정이 깨진 경우."""
    surf = np.asarray(surf, float); scene = np.asarray(scene, float)
    obs_surf  = surf * np.asarray(ill_target, float)
    obs_scene = scene * np.asarray(ill_scene, float)
    anchor = obs_scene.mean(axis=0)
    ratio = obs_surf / (anchor + 1e-9)
    return smp.weight[..., None] * ratio[None, None, :]

def field_dist(a, b):
    return float(np.linalg.norm(a - b) / np.sqrt(a.size))

ill_neutral = np.array([1.0, 1.0, 1.0])
sig_uniform = smp.signature(red, scene, ill_neutral)                       # 균일 조명
sig_spot    = signature_local(smp, red, scene,
                              ill_neutral, np.array([1.6, 1.0, 0.5]))      # 대상만 스포트라이트

print("[SMC] 균일 vs 스포트라이트:", round(field_dist(sig_uniform, sig_spot), 5))
```

**출력:**

```
[SMC] 균일 vs 스포트라이트: 0.64473
```

**해석:** 대상에만 따로 비추는 국소 조명에서는 $\ell$ 약분의 전제가 깨지고 SMC 서명이 크게 흔들린다(0.64). 이것은 모델의 *결함이 아니라 정직한 경계* 다 — 인간의 색 항등성도 비균일 조명에서 실제로 무너진다(연극 조명·스포트라이트 아래 색 판단의 어려움). 강점(균일 조명에서 완벽한 항등성)과 약점(비균일 조명에서 붕괴)이 *같은 가정* 에서 나온다.

## 🌉 설명적 간극

✅ **설명되는 것:** 색 항등성을 *표상 추정 없이* 재현하는 메커니즘. 색의 관계성(동시 대비)이 왜 자연스러운지(비율 표현이니까). 항등성이 *왜 깨지는지*(균일 조명 가정 위반). 색을 "행동 잠재성의 장" 으로 보면 항등성·대비·붕괴가 *하나의* 기제에서 나온다.

❌ **설명되지 않는 것:** 빨강의 *빨강임*(질적 느낌, quale). SMC 텐서가 조명에 불변이라는 사실은 "빨강을 본다는 것이 *어떠한가*" 를 한 글자도 건드리지 않는다. 모델은 "표면이 어떻게 행동하는가" 를 완벽히 부호화하면서도 그 부호화에 *왜 느낌이 동반되는가* 에는 침묵한다. 색을 점에서 장으로 옮겨도, 장에 *왜* 현상적 빨강이 깃드는가의 간극은 그대로 — 단지 *위치만* 망막 표상에서 감각운동 커플링으로 옮겨졌다.

## 🧬 횡단 원리

**불변량으로서의 의미(meaning-as-invariant).** 색을 *변화 속의 불변량*(비율)으로 정의하는 이 수법은 마음의 여러 층에서 반복된다. 객체 항등성, 음소 지각, 자기 동일성 — 모두 "변형 아래 무엇이 보존되는가" 로 정의된다. SMC 모델은 그 일반 원리의 색-사례다.

- **L0 (표상 없는 인지)** — 색을 점 표상 없이 *행위적 불변량* 으로 두는 것은, 표상 최소화가 어디까지 가능한지의 구체 증명이다. → [Ch6-05 심볼 접지](../ch6-representation-free-robotics/05-symbol-grounding.md)
- **L2 (체화 지각)** — 비율 불변성은 예측처리의 "조명을 설명변수로 추론" 과 *수렴* 한다. 둘은 같은 항등성을 다른 언어로 부호화한다.
- **L5 (자기 모델)** — 자아도 신체 신호의 *변화 속 불변량* 으로 구성된다. 색의 불변량이 자아 불변량의 미니어처다.
- **L6 (통합)** — 여러 감각운동 우연성이 하나의 "색 경험" 으로 묶이는 결합은, 통합이 횡단 원리로 회수되는 본체에서 다시 다뤄진다.

→ 참조: [Ch7-03 종합](./03-synthesis.md)

## 🪞 1인칭

빨간 사과를 노을 아래로 가져가 본다. 망막에 닿는 빛은 분명히 변했다 — 더 따뜻하고, 붉은 채널이 부풀었다. 그런데 사과는 *여전히 빨갛다*. 나는 "조명을 보정했다" 고 느끼지 않는다. 보정의 노동은 어디에도 경험되지 않는다. 빨강은 그냥, 거기, 변함없이 있다. 이 무노동의 항등성이야말로 SMC 모델이 포착하려는 것이다 — 항등성은 내가 *하는* 계산이 아니라, 내가 움직일 때 세계가 *드러내는* 법칙성이다.

그러나 모델이 0.0 을 출력해도 내 경험의 빨강은 0 으로 환원되지 않는다. 텐서는 "이 조명에서 이렇게 변한다" 를 완벽히 적지만, 그 적힘에는 *붉음의 따뜻한 느낌* 이 없다. 나는 그 느낌을 살고 있고, 코드는 그것 없이 항등성을 재현한다. 이 둘의 거리가 설명적 간극의 1인칭 얼굴이다.

## 📐 예측·반증

1. **균일 조명에서 색 항등성은 강건하고, 비균일(국소) 조명에서 체계적으로 무너진다.** 인간 관찰자도 장면 전체 조명 변화보다 대상-국소 조명 변화에서 색 판단 오차가 크게 증가해야 한다. *반증:* 국소 조명에서도 항등성이 유지되거나, 균일 조명에서 오히려 무너진다면 비율-불변 메커니즘은 틀렸다.

2. **항등성은 주변 표면(앵커)의 존재에 의존한다.** 대상을 *고립*(주변 표면 제거, 보이드 상황)시키면 비율을 잡을 앵커가 사라져 항등성이 약화돼야 한다. *반증:* 완전 고립된 색 자극에서도 항등성이 그대로면, 비율-앵커 가설은 기각된다.

3. **감각운동 레퍼토리를 넓히면(더 많은 방향·거리 샘플링) 항등성의 강건성이 단조 증가한다.** *반증:* 샘플링을 늘려도 강건성이 변하지 않거나 감소하면, "장(field) 표현" 의 이득은 허구다.

## 🤔 다음 질문

색을 표상 없이 안정시킬 수 있다면, *행동 전체* 는 표상 없이 어디까지 갈 수 있는가? 색은 정적 표면의 불변량이었다. 그러나 움직이는 로봇이 장애물을 피하고 목표에 닿는 *동적 행동* 도 내부 지도 없이 가능한가? 다음 문서는 색에서 행동으로 옮겨 — Brooks 의 포섭 아키텍처를 그리드 위에서 직접 돌려 — 표상 없는 인지의 *가능성과 한계* 를 코드로 긋는다.

---

> 🧩 **Principle** — 색은 저장된 점 표상이 아니라 움직임·조명에 대한 감각운동 우연성의 장이며, 색 항등성은 그 장의 비율 불변성으로 표상 추정 없이 재현된다.
> 🌉 **Boundary** — SMC 텐서가 조명에 완벽히 불변해도 "빨강을 본다는 것이 *어떠한가*" 는 부호화되지 않는다 — 간극은 망막에서 감각운동 커플링으로 위치만 옮겼다.
> 🪞 **Experience** — 노을 속 사과가 무노동으로 빨갛게 남을 때, 나는 보정을 *하지* 않고 세계가 드러내는 항등성을 *산다*.

## 📝 연습문제

**기초.** 실험 1 에서 SMC 거리가 `0.0` 이 나온 *대수적* 이유를 한 줄로 설명하라. `signature` 의 어느 연산이 조명 $\ell$ 을 약분시키는가?
<details><summary>해설</summary>
`ratio = obs_surf / anchor` 에서 분자 `obs_surf = surf*ill` 와 분모 `anchor = mean(scene*ill)` 가 *같은* $\ell$ 을 공유하므로 약분된다 — `(r_t⊙ℓ)/mean(r_i⊙ℓ) = r_t/mean(r_i)`. 비율이 조명에 독립이라 서명이 조명 불변이 되고, 따라서 두 조명의 서명 차가 0 이다.
</details>

**심화.** 실험 1 의 `naive_representation` 을 *비율* 표현으로 바꿔(대상값을 장면 평균으로 나눠 정규화) 점 표상도 항등성을 갖게 만들 수 있는가? 만들 수 있다면, 그것은 "SMC 가 표상보다 우월하다" 는 주장에 어떤 함의를 갖는가?
<details><summary>해설</summary>
가능하다 — 점 표상도 *장면 앵커 대비 비율* 로 정의하면 같은 약분으로 항등성을 얻는다. 함의: 항등성을 만드는 것은 "SMC 라는 형식" 자체가 아니라 *관계적(비율) 부호화* 다. 즉 행화의 진짜 기여는 "표상을 없앤 것" 이 아니라 *색의 단위를 점에서 관계로 옮긴 것* 이다. 이것은 행화와 (관계적) 표상주의가 생각보다 가깝다는 — 부정이 아니라 단위 재설정이라는 — 종합(Ch7-03)의 논점을 예고한다.
</details>

**논문 비평.** O'Regan & Noë (2001, *BBS*)는 색 경험이 "감각운동 지식의 행사" 라고 주장한다. 이 문서의 시뮬레이션은 *항등성*(기능)을 표상 없이 재현했지만 *경험*(질)은 건드리지 못했다. 그렇다면 시뮬레이션은 O'Regan·Noë 의 주장을 (a) 지지하는가, (b) 반박하는가, (c) 둘 다 아닌가? 설명적 간극(이 문서 ❌)을 근거로 논하라.
<details><summary>해설</summary>
(c) 에 가깝다. 시뮬레이션은 그들의 *기능적* 주장 — 색의 안정성이 감각운동 우연성에서 나온다 — 을 지지한다. 그러나 O'Regan·Noë 의 *더 강한* 주장 — 감각운동 지식의 행사가 색 *경험* 을 *구성한다* — 은 시뮬레이션으로 지지되지 않는다. 텐서는 항등성을 재현하면서도 현상적 빨강 없이 그렇게 하기 때문이다(❌). 따라서 시뮬레이션은 "약한 행화(기능)" 의 증거이되 "강한 행화(질의 구성)" 의 증거는 아니다. 비평의 핵심은 두 주장을 분리하고, 코드가 어느 쪽만 떠받치는지를 명확히 하는 것이다.
</details>

---

<div align="center">

[◀ 이전: 심볼 접지 문제](../ch6-representation-free-robotics/05-symbol-grounding.md) · [📚 README](../README.md) · [다음: 포섭 아키텍처 구현 ▶](./02-subsumption-implementation.md)

</div>
