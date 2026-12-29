# 테스트 프롬프트 모음

- 1~3번: 포즈 1 `pose_01.png`(원반 던지는 조각상)에 쓴 프롬프트
- 4번: 포즈 2 `pose_02.png`(한 손을 들고 서 있는 조각상)에 쓴 프롬프트. 자세와 맞지 않는 부분만 고침

## 1. 플라잉 스파게티 괴물 (`spaghetti`)

```text
Use the skeleton in the reference image only as a guide for body pose: torso bent forward and twisted, one arm swung high behind, the other hand reaching down to the bent front knee. The Flying Spaghetti Monster, a body made of tangled spaghetti with two meatballs as its eyes, throws a giant button mushroom like a discus, looking toward the mushroom, with thick spaghetti bundles as arms and legs. Full-body wide shot, eye level, 35mm lens. Strong side lighting makes the tomato sauce glisten. Arizona desert with red rock buttes. 1990s American comic book style, bold ink outlines, saturated flat colors, halftone dots. Clean finished image with one single character.
```

| 칸 | 내용 |
|---|---|
| 피사체 | 미트볼 2개가 눈, 스파게티가 몸을 이룸 |
| 동작 | 원반 대신 양송이 버섯을 던짐 |
| 카메라 | 전신 와이드 샷, 아이레벨, 35mm |
| 조명 | 소스가 반짝이는 측면광 |
| 환경 | 애리조나 사막 |
| 스타일 | 90년대 코믹스 |

기본값으로 채운 것: 시선(버섯 쪽), 면 다발로 된 팔다리, 붉은 바위산

## 2. 한국인 여성 (`woman`)

```text
Use the skeleton in the reference image only as a guide for body pose: torso bent forward and twisted, one arm swung high behind, the other hand reaching down to the bent front knee. A beautiful Korean woman in her twenties with hair tied in a low ponytail, wearing a modern hanbok jacket and wide-leg trousers, winds up to throw a large round jade bead like a discus, looking toward the bead. Full-body wide shot, eye level, 35mm lens. Bright sunny afternoon light, clear blue sky. In front of N Seoul Tower on Namsan mountain, the tower visible behind. Photorealistic fashion editorial photography. Clean finished image with one single character.
```

| 칸 | 내용 |
|---|---|
| 피사체 | 20대 한국인 여성, 낮게 묶은 머리, 현대식 한복 저고리 |
| 동작 | 옥구슬을 던지려는 자세 |
| 카메라 | 전신 와이드 샷, 아이레벨, 35mm |
| 조명 | 화창한 오후 |
| 환경 | 남산타워 앞 |
| 스타일 | 실사 패션 화보 |

기본값으로 채운 것: 시선(옥구슬 쪽), 하의(통 넓은 바지), 옥구슬 크기(크게)

## 3. 정장 입은 북극곰 (`polar_bear`)

```text
Use the skeleton in the reference image only as a guide for body pose: torso bent forward and twisted, one arm swung high behind, the other hand reaching down to the bent front knee. A polar bear standing on two legs, wearing a red three-button suit with an open-collar shirt and black sunglasses, winds up to throw a turtle shell like a discus, looking toward the shell. Full-body wide shot, eye level, 35mm lens. Stark high-contrast black and white lighting, deep hard shadows. Downtown Chicago street in the 1930s gangster era. Sin City style, neo-noir graphic novel, monochrome except for the vivid red suit. Clean finished image with one single character.
```

| 칸 | 내용 |
|---|---|
| 피사체 | 두 발로 선 북극곰, 빨간 쓰리버튼 정장, 노타이, 선글라스 |
| 동작 | 거북이 등껍질을 던지려는 순간 |
| 카메라 | 전신 와이드 샷, 아이레벨, 35mm |
| 조명 | 강렬한 흑백 대비 |
| 환경 | 갱스터 시대 시카고 도심 |
| 스타일 | 씬시티 스타일 |

기본값으로 채운 것: 시선(등껍질 쪽), 깃을 연 셔츠, 시대(1930년대), 정장만 빨간색으로 남김

## 4. 포즈 2용 프롬프트

인물, 카메라, 조명, 환경, 스타일은 1~3번과 같고 아래 세 가지만 다름.

| 고친 부분 | 포즈 1 | 포즈 2 |
|---|---|---|
| 자세 | 몸을 숙여 비틀고 한 팔을 뒤로 높이 듦 | 한 다리에 체중을 싣고 서서 한 손을 가슴 높이로 듦 |
| 동작 | 물건을 원반처럼 던짐 | 든 손에 물건을 쥠 |
| 시선 | 물건 쪽 | 차분히 앞쪽 |

### 플라잉 스파게티 괴물 (`spaghetti`)

```text
Use the skeleton in the reference image only as a guide for body pose: standing upright with weight on one straight leg, the other knee relaxed with the heel lifted, one arm hanging down at the side, the other elbow bent with the hand raised to chest height. The Flying Spaghetti Monster, a body made of tangled spaghetti with two meatballs as its eyes, holds a giant button mushroom in the raised hand, looking calmly ahead, with thick spaghetti bundles as arms and legs. Full-body wide shot, eye level, 35mm lens. Strong side lighting makes the tomato sauce glisten. Arizona desert with red rock buttes. 1990s American comic book style, bold ink outlines, saturated flat colors, halftone dots. Clean finished image with one single character.
```

### 한국인 여성 (`woman`)

```text
Use the skeleton in the reference image only as a guide for body pose: standing upright with weight on one straight leg, the other knee relaxed with the heel lifted, one arm hanging down at the side, the other elbow bent with the hand raised to chest height. A beautiful Korean woman in her twenties with hair tied in a low ponytail, wearing a modern hanbok jacket and wide-leg trousers, holds a large round jade bead in the raised hand, looking calmly ahead. Full-body wide shot, eye level, 35mm lens. Bright sunny afternoon light, clear blue sky. In front of N Seoul Tower on Namsan mountain, the tower visible behind. Photorealistic fashion editorial photography. Clean finished image with one single character.
```

### 정장 입은 북극곰 (`polar_bear`)

```text
Use the skeleton in the reference image only as a guide for body pose: standing upright with weight on one straight leg, the other knee relaxed with the heel lifted, one arm hanging down at the side, the other elbow bent with the hand raised to chest height. A polar bear standing on two legs, wearing a red three-button suit with an open-collar shirt and black sunglasses, holds a turtle shell in the raised hand, looking calmly ahead. Full-body wide shot, eye level, 35mm lens. Stark high-contrast black and white lighting, deep hard shadows. Downtown Chicago street in the 1930s gangster era. Sin City style, neo-noir graphic novel, monochrome except for the vivid red suit. Clean finished image with one single character.
```
